<template>
  <div class="page" @pointerdown.once="startBgm">
    <!-- 背景音乐：首次点击屏幕播放；替换 public/audio/bgm.mp3 即可换歌 -->
    <audio ref="bgmRef" src="/audio/bgm.mp3" loop preload="none"></audio>
    <!-- 全屏烟花背景（点击任意处也可放烟花） -->
    <FireworksCanvas ref="fwRef" />

    <!-- 夜空装饰：月亮、星星与流星 -->
    <div class="sky" aria-hidden="true">
      <svg class="moon" viewBox="0 0 80 80">
        <defs>
          <radialGradient id="moonGrad" cx="0.4" cy="0.35" r="0.9">
            <stop offset="0" stop-color="#fff8e1" />
            <stop offset="0.7" stop-color="#ffe9b0" />
            <stop offset="1" stop-color="#ffd98a" />
          </radialGradient>
        </defs>
        <circle cx="40" cy="40" r="34" fill="url(#moonGrad)" opacity="0.92" />
        <circle cx="30" cy="32" r="6" fill="#e8c887" opacity="0.5" />
        <circle cx="46" cy="48" r="9" fill="#e8c887" opacity="0.45" />
        <circle cx="52" cy="26" r="4" fill="#e8c887" opacity="0.5" />
      </svg>
      <span
        v-for="s in stars"
        :key="s.id"
        class="star"
        :style="{
          left: s.left,
          top: s.top,
          animationDelay: s.delay,
          animationDuration: s.dur,
          width: s.size + 'px',
          height: s.size + 'px',
        }"
      ></span>
      <span
        v-for="m in meteors"
        :key="'m' + m.id"
        class="meteor"
        :style="{ left: m.left, top: m.top, animationDelay: m.delay, animationDuration: m.dur }"
      ></span>
    </div>

    <!-- 三幕叠在同一网格单元：离场的一幕不再挤占入场那幕的布局 -->
    <main class="stage">
      <!-- 第一幕：信封 -->
      <Transition name="scene">
        <section v-if="scene === 'envelope'" class="scene" key="envelope">
          <div class="opening-photo">
            <img src="/media/e38d30.webp" alt="" />
          </div>
          <p class="kicker">A LITTLE SURPRISE FOR YOU</p>
          <h1 class="title hand">Happy Birthday</h1>
          <Envelope :opening="envelopeOpened" @click="openEnvelope" />
        </section>
      </Transition>

      <!-- 第二幕：读信 -->
      <Transition name="scene">
        <section v-if="scene === 'letter'" class="scene scene--drop" key="letter">
          <LetterCard @next="goCake" />
        </section>
      </Transition>

      <!-- 第三幕：蛋糕许愿 -->
      <Transition name="scene">
        <section v-if="scene === 'cake'" class="scene" key="cake">
          <Transition name="swap" mode="out-in">
            <p class="wish-text" :key="celebrated">
              {{ celebrated ? '愿望一定会实现' : '读完信了，许个愿吧' }}
            </p>
          </Transition>
          <CakeScene @blow="celebrate" @reset="resetCake" />
          <Transition name="zoom">
            <h2 v-if="celebrated" class="hand grand-title">
              Happy Birthday
            </h2>
          </Transition>
        </section>
      </Transition>
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import confetti from 'canvas-confetti'
import FireworksCanvas from './components/FireworksCanvas.vue'
import Envelope from './components/Envelope.vue'
import LetterCard from './components/LetterCard.vue'
import CakeScene from './components/CakeScene.vue'

// 预加载所有照片，避免拆信封瞬间才加载导致卡顿
;['/media/51d03b.webp', '/media/734c7b.webp', '/media/b4ea5f.webp', '/media/e18ec0.webp', '/media/e38d30.webp'].forEach((src) => {
  const img = new Image()
  img.src = src
})

const bgmRef = ref(null)
let bgmStarted = false

// 首次点击屏幕开始播放背景音乐（浏览器要求用户交互后才能播放）
function startBgm() {
  if (bgmStarted) return
  bgmStarted = true
  bgmRef.value?.play().catch(() => {})
}

const scene = ref('envelope')
const envelopeOpened = ref(false)
const celebrated = ref(false)
const fwRef = ref(null)

const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches

// Seeded LCG: a fixed sky every load, but without the diagonal banding that
// `(i * 37) % 98` produced.
function rand(seed) {
  let s = seed
  return () => ((s = (s * 1664525 + 1013904223) >>> 0) / 4294967296)
}

const starRand = rand(20260825)
const stars = Array.from({ length: 46 }, (_, i) => ({
  id: i,
  left: `${(starRand() * 98).toFixed(2)}%`,
  top: `${(starRand() * 88).toFixed(2)}%`,
  delay: `${(starRand() * 4).toFixed(2)}s`,
  dur: `${(2.2 + starRand() * 2.6).toFixed(2)}s`,
  size: +(1.2 + starRand() * 2).toFixed(2),
}))

const meteorRand = rand(77)
const meteors = reduced
  ? []
  : Array.from({ length: 3 }, (_, i) => ({
      id: i,
      left: `${(10 + meteorRand() * 60).toFixed(1)}%`,
      top: `${(meteorRand() * 30).toFixed(1)}%`,
      delay: `${(i * 6 + meteorRand() * 5).toFixed(1)}s`,
      dur: `${(2.4 + meteorRand() * 1.6).toFixed(1)}s`,
    }))

function openEnvelope() {
  if (envelopeOpened.value) return
  envelopeOpened.value = true
  // Wait out the flap (0.65s) plus the letter sliding clear of the envelope,
  // so the scene swap starts while that letter is still rising.
  setTimeout(() => {
    scene.value = 'letter'
  }, 2100)
}

function goCake() {
  scene.value = 'cake'
}

function celebrate() {
  celebrated.value = true
  // Rockets start with the puff of smoke; confetti lands a beat later so the
  // candles are visibly out before the screen fills.
  fwRef.value?.salute()

  const base = {
    spread: 80,
    ticks: 240,
    gravity: 0.85,
    decay: 0.93,
    startVelocity: 36,
    colors: ['#ffd166', '#ff6b9d', '#4ecdc4', '#b388ff', '#ff9f68'],
    zIndex: 60,
    disableForReducedMotion: true,
  }
  setTimeout(() => {
    confetti({ ...base, particleCount: 120, origin: { x: 0.12, y: 0.7 } })
    confetti({ ...base, particleCount: 120, origin: { x: 0.88, y: 0.7 } })
  }, 220)
  setTimeout(() => {
    confetti({ ...base, particleCount: 70, shapes: ['star'], spread: 110, origin: { x: 0.5, y: 0.4 } })
  }, 560)
}

function resetCake() {
  celebrated.value = false
}
</script>

<style scoped>
.page {
  position: relative;
  min-height: 100vh;
  min-height: 100svh;
  display: flex;
  flex-direction: column;
  align-items: center;
  overflow: hidden;
}

/* ===== 夜空装饰 ===== */
.sky {
  position: fixed;
  inset: 0;
  pointer-events: none;
  z-index: 0;
  /* 星云光晕：几团柔和的紫色/蓝色光斑，让夜空更有层次 */
  background:
    radial-gradient(ellipse 60% 40% at 22% 28%, rgba(120, 76, 180, 0.22), transparent 70%),
    radial-gradient(ellipse 55% 45% at 78% 62%, rgba(52, 82, 156, 0.2), transparent 70%),
    radial-gradient(ellipse 40% 30% at 60% 16%, rgba(150, 90, 200, 0.16), transparent 70%);
}

.moon {
  position: absolute;
  top: 7vh;
  right: 8vw;
  width: 76px;
  height: 76px;
  filter: drop-shadow(0 0 26px rgba(255, 233, 176, 0.55));
  animation: float-soft 7s ease-in-out infinite;
}

.star {
  position: absolute;
  border-radius: 50%;
  background: #fff;
  animation: twinkle 2.6s ease-in-out infinite;
  box-shadow: 0 0 6px rgba(255, 255, 255, 0.7);
}

.meteor {
  position: absolute;
  width: 2px;
  height: 2px;
  border-radius: 50%;
  background: #fff;
  box-shadow: 0 0 8px 1px rgba(255, 255, 255, 0.85);
  opacity: 0;
  animation: meteor-fall 3s linear infinite;
}

/* The tail is drawn backwards along the travel direction. */
.meteor::after {
  content: '';
  position: absolute;
  top: 50%;
  right: 0;
  width: 90px;
  height: 1px;
  transform: translateY(-50%) rotate(-45deg);
  transform-origin: right center;
  background: linear-gradient(to left, rgba(255, 255, 255, 0.8), transparent);
}

@keyframes meteor-fall {
  0% {
    opacity: 0;
    transform: translate3d(0, 0, 0);
  }
  6% {
    opacity: 1;
  }
  38% {
    opacity: 1;
  }
  46%,
  100% {
    opacity: 0;
    transform: translate3d(-260px, 260px, 0);
  }
}

/* ===== 场景舞台 ===== */
.stage {
  position: relative;
  z-index: 2;
  flex: 1;
  width: min(560px, 94vw);
  display: grid;
}

.scene {
  /* All three acts share one cell — no reflow when two overlap mid-transition. */
  grid-area: 1 / 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 7vh 0 4vh;
}

/* ===== 第一幕 ===== */
.opening-photo {
  position: fixed;
  top: 5vh;
  left: 50%;
  transform: translateX(-50%);
  z-index: 5;
  pointer-events: none;
}

.opening-photo img {
  width: min(360px, 86vw);
  border-radius: 16px;
  border: 3px solid rgba(250, 246, 239, 0.4);
  box-shadow: 0 18px 44px rgba(0, 0, 0, 0.55);
  display: block;
  animation: opening-img 3.4s var(--ease-out) 0.1s both;
}

/* 从屏幕外飞入（zoom in），不旋转 → 停留 → 由大到小慢慢消失 */
@keyframes opening-img {
  0% {
    opacity: 0;
    transform: translateY(-60px) scale(0.4);
  }
  24% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
  70% {
    opacity: 1;
    transform: scale(1);
  }
  100% {
    opacity: 0;
    transform: scale(0.2);
  }
}

.kicker {
  font-size: 13.5px;
  letter-spacing: 4px;
  color: rgba(250, 246, 239, 0.82);
  margin-bottom: 14px;
}

.title {
  font-size: clamp(52px, 12vw, 84px);
  font-weight: 700;
  color: var(--gold);
  animation: glow-pulse 3.2s ease-in-out infinite;
  margin-bottom: 30px;
  text-align: center;
  line-height: 1.15;
}

/* ===== 第三幕 ===== */
.wish-text {
  font-size: 15px;
  letter-spacing: 3px;
  color: rgba(250, 246, 239, 0.85);
  margin-bottom: 34px;
}

.grand-title {
  margin-top: 26px;
  font-size: clamp(44px, 10vw, 68px);
  font-weight: 600;
  text-align: center;
  line-height: 1.2;
  color: var(--gold);
  text-shadow: 0 0 30px rgba(255, 209, 102, 0.5);
}

/* ===== 场景切换 ===== */
.scene-enter-active {
  /* Held back so the outgoing act has cleared before this one arrives. */
  transition: opacity 0.55s ease 0.18s, transform 0.62s var(--ease-out) 0.18s, filter 0.55s ease 0.18s;
}

.scene-leave-active {
  transition: opacity 0.36s ease, transform 0.44s var(--ease-in), filter 0.36s ease;
}

.scene-enter-from {
  opacity: 0;
  transform: translateY(34px) scale(0.985);
  filter: blur(8px);
}

.scene-leave-to {
  opacity: 0;
  transform: translateY(-26px) scale(0.985);
  filter: blur(8px);
}

/* 信纸那幕从上方来：上一幕的信纸是往上飘走的，方向要接得住 */
.scene--drop.scene-enter-from {
  transform: translateY(-26px) scale(0.985);
}

/* 庆祝标题弹入 / 收回 */
.zoom-enter-active {
  transition: opacity 0.5s ease, transform 0.7s var(--ease-back);
}
.zoom-leave-active {
  transition: opacity 0.3s ease, transform 0.3s var(--ease-in);
}
.zoom-enter-from {
  opacity: 0;
  transform: scale(0.5);
}
.zoom-leave-to {
  opacity: 0;
  transform: scale(0.8) translateY(10px);
}

/* 许愿文案交替 */
.swap-enter-active,
.swap-leave-active {
  transition: opacity 0.28s ease, transform 0.28s var(--ease-out);
}
.swap-enter-from {
  opacity: 0;
  transform: translateY(8px);
}
.swap-leave-to {
  opacity: 0;
  transform: translateY(-8px);
}

@media (max-width: 480px) {
  .moon {
    width: 52px;
    height: 52px;
    top: 4vh;
    right: 6vw;
  }

  .scene {
    padding: 4vh 0;
    justify-content: center;
  }

  .kicker {
    font-size: 12.5px;
    letter-spacing: 3px;
  }

  .title {
    margin-bottom: 28px;
  }
}
</style>
