<template>
  <canvas ref="canvasRef" class="fireworks" @pointerdown="onPointer"></canvas>
</template>

<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue'

const canvasRef = ref(null)

const COLORS = ['#ffd166', '#ff6b9d', '#4ecdc4', '#b388ff', '#ff9f68', '#8ac6ff']

const REDUCED = window.matchMedia('(prefers-reduced-motion: reduce)').matches

// Hard ceiling so held-down taps can never grind the frame loop down.
const MAX_PARTICLES = REDUCED ? 320 : 1500

let ctx = null
let rafId = 0
let particles = []
let rockets = []
let flashes = []
let W = 0
let H = 0
let running = true

/* ---------- glow sprites ---------- */
// One pre-rendered radial sprite per colour: a single drawImage buys the
// halo that per-particle shadowBlur would cost a full-canvas blur for.
const sprites = new Map()

function rgba(hex, a) {
  const n = parseInt(hex.slice(1), 16)
  return `rgba(${(n >> 16) & 255}, ${(n >> 8) & 255}, ${n & 255}, ${a})`
}

function sprite(color) {
  let c = sprites.get(color)
  if (c) return c
  const size = 64
  c = document.createElement('canvas')
  c.width = c.height = size
  const g = c.getContext('2d')
  const grad = g.createRadialGradient(32, 32, 0, 32, 32, 32)
  grad.addColorStop(0, rgba(color, 1))
  grad.addColorStop(0.22, rgba(color, 0.75))
  grad.addColorStop(0.55, rgba(color, 0.16))
  grad.addColorStop(1, rgba(color, 0))
  g.fillStyle = grad
  g.fillRect(0, 0, size, size)
  sprites.set(color, c)
  return c
}

/* ---------- particles ---------- */
class Spark {
  constructor(x, y, color, opts = {}) {
    this.x = x
    this.y = y
    const angle = opts.angle ?? Math.random() * Math.PI * 2
    const speed = opts.speed ?? Math.random() * 5.2 + 1.8
    this.vx = Math.cos(angle) * speed
    this.vy = Math.sin(angle) * speed
    this.color = color
    this.sprite = sprite(color)
    this.life = 1
    this.decay = opts.decay ?? Math.random() * 0.014 + 0.008
    this.size = opts.size ?? Math.random() * 2.2 + 0.8
    this.gravity = opts.gravity ?? 0.045
    this.drag = opts.drag ?? 0.985
    // Staggered twinkle keeps a burst from reading as one flat blob.
    this.twinkle = opts.twinkle ?? Math.random() < 0.3
    this.phase = Math.random() * Math.PI * 2
  }

  update() {
    this.vx *= this.drag
    this.vy = this.vy * this.drag + this.gravity
    this.x += this.vx
    this.y += this.vy
    this.life -= this.decay
    this.phase += 0.35
  }

  draw() {
    let a = this.life > 0 ? this.life : 0
    if (this.twinkle) a *= 0.55 + 0.45 * Math.sin(this.phase)
    // Fade the halo in as the core dies out, so sparks wink rather than blink.
    const d = this.size * (7 + (1 - this.life) * 3)
    ctx.globalAlpha = a
    ctx.drawImage(this.sprite, this.x - d / 2, this.y - d / 2, d, d)
  }
}

// Short, slow, heavy sparks — a rocket trail, not a mini explosion.
class Trail extends Spark {
  constructor(x, y, color) {
    super(x, y, color, {
      speed: Math.random() * 0.6,
      decay: Math.random() * 0.05 + 0.045,
      size: Math.random() * 1.1 + 0.5,
      gravity: 0.02,
      drag: 0.92,
      twinkle: false,
    })
  }
}

class Rocket {
  constructor(x, targetY, color) {
    this.x = x
    this.y = H + 8
    this.targetY = targetY
    this.vy = -(Math.random() * 2.4 + 8.2)
    this.drift = (Math.random() - 0.5) * 0.6
    this.color = color ?? COLORS[(Math.random() * COLORS.length) | 0]
    this.shell = Math.random()
  }

  update() {
    this.y += this.vy
    this.x += this.drift
    // Decelerate on the way up so the apex hangs for a beat.
    this.vy += 0.12
    if (particles.length < MAX_PARTICLES) {
      for (let i = 0; i < 2; i++) {
        particles.push(new Trail(this.x + (Math.random() - 0.5) * 2.4, this.y + 4, '#ffd166'))
      }
    }
  }

  draw() {
    ctx.globalAlpha = 1
    ctx.drawImage(sprite('#fff3c4'), this.x - 9, this.y - 9, 18, 18)
  }

  get exploded() {
    // vy >= 0 catches a rocket that stalls below its target instead of
    // letting it fall back to the ground still burning.
    return this.y <= this.targetY || this.vy >= 0
  }
}

// The white core of a detonation: one frame of bloom, gone in ~0.25s.
class Flash {
  constructor(x, y, color) {
    this.x = x
    this.y = y
    this.sprite = sprite(color)
    this.life = 1
  }

  update() {
    this.life -= 0.075
  }

  draw() {
    const d = 40 + (1 - this.life) * 190
    ctx.globalAlpha = this.life * this.life * 0.75
    ctx.drawImage(this.sprite, this.x - d / 2, this.y - d / 2, d, d)
  }
}

/* ---------- bursts ---------- */
function push(p) {
  if (particles.length < MAX_PARTICLES) particles.push(p)
}

// peony = round, ring = flat expanding disc, willow = slow heavy droop.
function burst(x, y, color, shell = Math.random()) {
  flashes.push(new Flash(x, y, color))
  const secondary = Math.random() < 0.35 ? COLORS[(Math.random() * COLORS.length) | 0] : color

  if (shell < 0.22) {
    // ring: fixed speed on an even angular sweep reads as a expanding circle
    const count = REDUCED ? 30 : 76
    const spin = Math.random() * Math.PI
    for (let i = 0; i < count; i++) {
      push(new Spark(x, y, i % 5 === 0 ? secondary : color, {
        angle: spin + (i / count) * Math.PI * 2,
        speed: 4.6 + Math.random() * 0.7,
        decay: Math.random() * 0.01 + 0.009,
        gravity: 0.03,
      }))
    }
    return
  }

  if (shell < 0.4) {
    // willow: long-lived, heavy, drags into falling strands
    const count = REDUCED ? 26 : 62
    for (let i = 0; i < count; i++) {
      push(new Spark(x, y, color, {
        speed: Math.random() * 3.4 + 1.2,
        decay: Math.random() * 0.005 + 0.004,
        gravity: 0.075,
        drag: 0.975,
        size: Math.random() * 1.6 + 0.7,
        twinkle: Math.random() < 0.55,
      }))
    }
    return
  }

  // peony: the default round burst, with a denser slow core
  const count = REDUCED ? 34 : 90 + ((Math.random() * 50) | 0)
  for (let i = 0; i < count; i++) {
    push(new Spark(x, y, i % 7 === 0 ? secondary : color))
  }
  for (let i = 0; i < (REDUCED ? 8 : 26); i++) {
    push(new Spark(x, y, color, { speed: Math.random() * 1.6, decay: 0.02, size: Math.random() * 1.4 + 1 }))
  }
}

function launch(x) {
  const px = x ?? Math.random() * W * 0.8 + W * 0.1
  rockets.push(new Rocket(px, Math.random() * H * 0.32 + H * 0.12))
}

/* ---------- loop ---------- */
function resize() {
  const canvas = canvasRef.value
  if (!canvas) return
  // 用 getBoundingClientRect 拿精确 CSS 尺寸（微信缩放/地址栏下更稳），
  // DPR 每次现算，避免高分屏/微信里 canvas 被拉伸变形
  const rect = canvas.getBoundingClientRect()
  const dpr = Math.min(window.devicePixelRatio || 1, 2)
  W = rect.width
  H = rect.height
  canvas.width = Math.round(W * dpr)
  canvas.height = Math.round(H * dpr)
  ctx = canvas.getContext('2d')
  // Draw in CSS pixels: velocities and gravity stay identical across DPRs.
  ctx.setTransform(dpr, 0, 0, dpr, 0, 0)
}

function frame() {
  // Erase instead of painting a backdrop — the canvas stays transparent so the
  // body's night gradient shows through, and trails actually persist.
  ctx.globalCompositeOperation = 'destination-out'
  ctx.globalAlpha = 1
  ctx.fillStyle = '#000'
  ctx.fillRect(0, 0, W, H)

  // Additive: overlapping sparks bloom towards white like real fireworks.
  ctx.globalCompositeOperation = 'lighter'

  rockets = rockets.filter((r) => {
    r.update()
    if (r.exploded) {
      burst(r.x, r.y, r.color, r.shell)
      return false
    }
    r.draw()
    return true
  })

  flashes = flashes.filter((f) => {
    f.update()
    if (f.life <= 0) return false
    f.draw()
    return true
  })

  particles = particles.filter((p) => {
    p.update()
    if (p.life <= 0 || p.y > H + 40) return false
    p.draw()
    return true
  })

  ctx.globalAlpha = 1
  ctx.globalCompositeOperation = 'source-over'
  rafId = requestAnimationFrame(frame)
}

/* ---------- scheduling ---------- */
let timerId = 0

function tick() {
  if (running) launch()
  // Vary the gap so the sky never falls into a metronome rhythm.
  timerId = setTimeout(tick, 1100 + Math.random() * 1600)
}

function onVisibility() {
  running = !document.hidden
  if (running) {
    // Nothing advanced while hidden; drop the stale backlog rather than
    // firing every queued rocket at once on return.
    rockets = []
    particles = []
    flashes = []
  }
}

function onPointer(e) {
  const rect = canvasRef.value.getBoundingClientRect()
  const x = e.clientX - rect.left
  const y = e.clientY - rect.top
  burst(x, y, COLORS[(Math.random() * COLORS.length) | 0])
}

// Fired when the candles go out: a rising volley, tight then spread wide.
function salute() {
  const shots = REDUCED ? 4 : 10
  for (let i = 0; i < shots; i++) {
    setTimeout(() => {
      if (!running) return
      const spread = 0.18 + (i / shots) * 0.62
      launch(W * (Math.random() < 0.5 ? spread : 1 - spread))
    }, i * 145)
  }
}

onMounted(() => {
  resize()
  window.addEventListener('resize', resize)
  // 微信等内置浏览器地址栏收起/展开会改视口高度，实时纠正 canvas 尺寸
  if (typeof ResizeObserver !== 'undefined' && canvasRef.value) {
    new ResizeObserver(() => resize()).observe(canvasRef.value)
  }
  document.addEventListener('visibilitychange', onVisibility)
  frame()
  if (!REDUCED) launch()
  tick()
})

onBeforeUnmount(() => {
  cancelAnimationFrame(rafId)
  clearTimeout(timerId)
  window.removeEventListener('resize', resize)
  document.removeEventListener('visibilitychange', onVisibility)
})

defineExpose({ salute, launch })
</script>

<style scoped>
.fireworks {
  position: fixed;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
  pointer-events: auto;
  cursor: crosshair;
  /* Own layer: the canvas repaints every frame, the gradient behind it must not. */
  will-change: transform;
}
</style>
