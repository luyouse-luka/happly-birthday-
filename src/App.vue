<template>
  <div class="page">
    <!-- 全屏烟花背景（点击任意处也可放烟花） -->
    <FireworksCanvas ref="fwRef" />

    <!-- 夜空装饰：月亮与星星 -->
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
        :style="{ left: s.left, top: s.top, animationDelay: s.delay, width: s.size + 'px', height: s.size + 'px' }"
      ></span>
    </div>

    <!-- 第一幕：信封 -->
    <Transition name="scene">
      <section v-if="scene === 'envelope'" class="scene" key="envelope">
        <p class="kicker">A LITTLE SURPRISE FOR YOU</p>
        <h1 class="title hand">Happy Birthday</h1>
        <Envelope :opening="envelopeOpened" @click="openEnvelope" />
      </section>
    </Transition>

    <!-- 第二幕：读信 -->
    <Transition name="scene">
      <section v-if="scene === 'letter'" class="scene" key="letter">
        <LetterCard @next="scene = 'cake'" />
      </section>
    </Transition>

    <!-- 第三幕：蛋糕许愿 -->
    <Transition name="scene">
      <section v-if="scene === 'cake'" class="scene" key="cake">
        <p class="wish-text">{{ celebrated ? '愿望一定会实现' : '读完信了，许个愿吧' }}</p>
        <CakeScene @blow="celebrate" @reset="resetCake" />
        <Transition name="zoom">
          <h2 v-if="celebrated" class="hand grand-title">
            Happy Birthday
            <span class="grand-name">{{ config.name }}</span>
          </h2>
        </Transition>
      </section>
    </Transition>

    <footer class="footer">Made with ♥ · Vue 3</footer>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import confetti from 'canvas-confetti'
import config from './config'
import FireworksCanvas from './components/FireworksCanvas.vue'
import Envelope from './components/Envelope.vue'
import LetterCard from './components/LetterCard.vue'
import CakeScene from './components/CakeScene.vue'

const scene = ref('envelope')
const envelopeOpened = ref(false)
const celebrated = ref(false)
const fwRef = ref(null)

// 静态星星（随机分布）
const stars = Array.from({ length: 26 }, (_, i) => ({
  id: i,
  left: `${(i * 37 + 13) % 98}%`,
  top: `${(i * 53 + 7) % 55}%`,
  delay: `${(i % 7) * 0.5}s`,
  size: 1.5 + (i % 3),
}))

function openEnvelope() {
  if (envelopeOpened.value) return
  envelopeOpened.value = true
  setTimeout(() => {
    scene.value = 'letter'
  }, 950)
}

function celebrate() {
  celebrated.value = true
  // 烟花齐射
  fwRef.value?.salute()
  // 彩带
  const base = {
    spread: 80,
    ticks: 240,
    gravity: 0.85,
    decay: 0.93,
    startVelocity: 36,
    colors: ['#ffd166', '#ff6b9d', '#4ecdc4', '#b388ff', '#ff9f68'],
    zIndex: 60,
  }
  confetti({ ...base, particleCount: 120, origin: { x: 0.12, y: 0.7 } })
  confetti({ ...base, particleCount: 120, origin: { x: 0.88, y: 0.7 } })
  setTimeout(() => {
    confetti({ ...base, particleCount: 70, shapes: ['star'], spread: 110, origin: { x: 0.5, y: 0.4 } })
  }, 300)
}

function resetCake() {
  celebrated.value = false
}
</script>

<style scoped>
.page {
  position: relative;
  min-height: 100vh;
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

/* ===== 场景布局 ===== */
.scene {
  position: relative;
  z-index: 2;
  flex: 1;
  width: min(560px, 94vw);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 7vh 0 4vh;
}

/* ===== 第一幕 ===== */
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
  margin-bottom: 48px;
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

.grand-name {
  display: block;
  font-size: clamp(30px, 7vw, 46px);
  color: var(--rose);
  text-shadow: 0 0 24px rgba(255, 107, 157, 0.55);
}

/* ===== 场景切换 ===== */
.scene-enter-active,
.scene-leave-active {
  transition: all 0.55s cubic-bezier(0.65, 0, 0.35, 1);
}

.scene-enter-from {
  opacity: 0;
  transform: translateY(34px);
}

.scene-leave-to {
  opacity: 0;
  transform: translateY(-26px);
}

/* 庆祝标题弹入 */
.zoom-enter-active {
  transition: all 0.7s cubic-bezier(0.34, 1.56, 0.64, 1);
}
.zoom-enter-from {
  opacity: 0;
  transform: scale(0.5);
}

/* ===== 页脚 ===== */
.footer {
  position: relative;
  z-index: 2;
  padding: 14px 0 22px;
  font-size: 12px;
  color: rgba(250, 246, 239, 0.5);
  letter-spacing: 2px;
}

@media (max-width: 480px) {
  .moon {
    width: 52px;
    height: 52px;
    top: 4vh;
    right: 6vw;
  }

  .scene {
    padding: 5vh 0 3vh;
    justify-content: flex-start;
    padding-top: 9vh;
  }

  .kicker {
    font-size: 12.5px;
    letter-spacing: 3px;
  }

  .title {
    margin-bottom: 36px;
  }
}
</style>
