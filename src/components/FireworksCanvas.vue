<template>
  <canvas ref="canvasRef" class="fireworks" @click="onClick"></canvas>
</template>

<script setup>
import { onMounted, onBeforeUnmount, ref } from 'vue'

const canvasRef = ref(null)

const COLORS = ['#ffd166', '#ff6b9d', '#4ecdc4', '#b388ff', '#ff9f68', '#8ac6ff']

let ctx = null
let rafId = 0
let particles = []
let rockets = []
let W = 0
let H = 0

// 爆炸粒子
class Spark {
  constructor(x, y, color) {
    this.x = x
    this.y = y
    const angle = Math.random() * Math.PI * 2
    const speed = Math.random() * 5.2 + 1.8
    this.vx = Math.cos(angle) * speed
    this.vy = Math.sin(angle) * speed
    this.color = color
    this.life = 1
    this.decay = Math.random() * 0.014 + 0.008
    this.size = Math.random() * 2.2 + 0.8
    this.gravity = 0.045
    this.drag = 0.985
  }

  update() {
    this.vx *= this.drag
    this.vy = this.vy * this.drag + this.gravity
    this.x += this.vx
    this.y += this.vy
    this.life -= this.decay
  }

  draw() {
    ctx.globalAlpha = Math.max(this.life, 0)
    ctx.fillStyle = this.color
    ctx.beginPath()
    ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2)
    ctx.fill()
    ctx.globalAlpha = 1
  }
}

// 上升的火箭（带金色拖尾）
class Rocket {
  constructor(x, targetY) {
    this.x = x
    this.y = H + 8
    this.targetY = targetY
    this.vy = -(Math.random() * 2.4 + 8.2)
    this.color = COLORS[(Math.random() * COLORS.length) | 0]
  }

  update() {
    this.y += this.vy
    this.vy += 0.12 // 加速上升
    // 拖尾火花
    for (let i = 0; i < 3; i++) {
      particles.push(
        new Spark(
          this.x + (Math.random() - 0.5) * 3,
          this.y + 4,
          '#ffd166'
        )
      )
    }
  }

  draw() {
    ctx.fillStyle = '#fff3c4'
    ctx.beginPath()
    ctx.arc(this.x, this.y, 2.2, 0, Math.PI * 2)
    ctx.fill()
  }

  get exploded() {
    return this.y <= this.targetY
  }
}

// 发射一枚烟花（随机位置、随机爆炸高度）
function launch(x) {
  const px = x ?? Math.random() * W * 0.8 + W * 0.1
  rockets.push(new Rocket(px, Math.random() * H * 0.32 + H * 0.12))
}

// 爆炸
function burst(x, y, color) {
  const count = 90 + ((Math.random() * 50) | 0)
  for (let i = 0; i < count; i++) {
    particles.push(new Spark(x, y, color))
  }
}

function resize() {
  const canvas = canvasRef.value
  if (!canvas) return
  W = canvas.width = canvas.offsetWidth * devicePixelRatio
  H = canvas.height = canvas.offsetHeight * devicePixelRatio
  ctx = canvas.getContext('2d')
}

function frame() {
  ctx.clearRect(0, 0, W, H)
  // 半透明残影，让拖尾自然衰减
  ctx.fillStyle = 'rgba(11, 16, 38, 0.16)'
  ctx.fillRect(0, 0, W, H)

  rockets = rockets.filter((r) => {
    r.update()
    if (r.exploded) {
      burst(r.x, r.y, r.color)
      return false
    }
    r.draw()
    return true
  })

  particles = particles.filter((p) => {
    p.update()
    if (p.life <= 0) return false
    p.draw()
    return true
  })

  rafId = requestAnimationFrame(frame)
}

// 定时自动发射
let timerId = 0
function startAuto() {
  launch()
  timerId = setInterval(() => launch(), 1500)
}

function onClick(e) {
  const rect = canvasRef.value.getBoundingClientRect()
  const x = (e.clientX - rect.left) * devicePixelRatio
  const y = (e.clientY - rect.top) * devicePixelRatio
  burst(x, y, COLORS[(Math.random() * COLORS.length) | 0])
  burst(x + 30, y - 20, COLORS[(Math.random() * COLORS.length) | 0])
}

// 齐射（吹蜡烛时调用）
function salute() {
  for (let i = 0; i < 8; i++) {
    setTimeout(() => launch(), i * 170)
  }
}

onMounted(() => {
  resize()
  window.addEventListener('resize', resize)
  frame()
  startAuto()
})

onBeforeUnmount(() => {
  cancelAnimationFrame(rafId)
  clearInterval(timerId)
  window.removeEventListener('resize', resize)
})

defineExpose({ salute })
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
}
</style>
