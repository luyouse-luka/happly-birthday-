<template>
  <div class="envelope-stage" :class="{ opening }" @mousemove="onTilt" @mouseleave="resetTilt">
    <div class="env-holder">
      <!-- 从信封背后升起并飘出，填掉翻盖结束到切场景之间的空档 -->
      <div class="letter-slip" aria-hidden="true"></div>

      <!-- 打开信封时，人物照从信封里散射飘出 -->
      <div class="burst" aria-hidden="true">
        <img
          v-for="(p, i) in photos"
          :key="p"
          :src="p"
          class="burst-photo"
          :style="photoStyle(i)"
        />
      </div>

      <svg
      class="envelope-svg"
      :style="{ '--tilt-x': tiltX + 'deg', '--tilt-y': tiltY + 'deg' }"
      viewBox="0 0 320 220"
      fill="none"
      xmlns="http://www.w3.org/2000/svg"
    >
      <!-- 信封主体 -->
      <g class="env-body">
        <!-- 背面 -->
        <rect x="14" y="26" width="292" height="178" rx="10" fill="#e8dcc8" />
        <rect x="14" y="26" width="292" height="178" rx="10" fill="url(#paperGrad)" />
        <!-- 内衬 -->
        <path d="M20 34 L160 130 L300 34 L300 198 L20 198 Z" fill="#3a2d3f" opacity="0.92" />
        <!-- 左右折边 -->
        <path d="M20 34 L70 180 L96 196 L20 198 Z" fill="#f2e8d5" />
        <path d="M300 34 L250 180 L224 196 L300 198 Z" fill="#f2e8d5" />
      </g>

      <!-- 封盖（点击后翻转） -->
      <g class="env-flap">
        <path d="M160 68 L292 34 Q160 84 28 34 L160 68 Z" fill="#f7efdd" stroke="#d9c9ab" stroke-width="2" />
        <!-- 封盖内面（翻开后可见） -->
        <path d="M160 68 L292 34 Q160 84 28 34 L160 68 Z" fill="#efe3c8" class="flap-inner" />
        <!-- 折痕线 -->
        <line x1="28" y1="38" x2="292" y2="38" stroke="#d9c9ab" stroke-width="1.5" stroke-dasharray="4 5" opacity="0.7" />
      </g>

      <!-- 火漆印章 -->
      <g class="seal">
        <circle cx="160" cy="58" r="24" fill="#a03a4e" />
        <circle cx="160" cy="58" r="24" fill="url(#sealGrad)" />
        <circle cx="160" cy="58" r="17" fill="none" stroke="#f7efdd" stroke-width="1.6" stroke-dasharray="2.5 3" opacity="0.9" />
        <path
          d="M160 48 C166 52 166 64 160 68 C154 64 154 52 160 48 Z"
          fill="#f7efdd"
          opacity="0.9"
        />
      </g>

      <defs>
        <linearGradient id="paperGrad" x1="0" y1="0" x2="0" y2="1">
          <stop offset="0" stop-color="#f7efdd" />
          <stop offset="1" stop-color="#e8dcc8" />
        </linearGradient>
        <radialGradient id="sealGrad" cx="0.35" cy="0.3" r="1">
          <stop offset="0" stop-color="#c04a62" />
          <stop offset="1" stop-color="#8a2d41" />
        </radialGradient>
      </defs>
      </svg>
    </div>

    <p class="hint" :class="{ 'hint--gone': opening }">点开信封，有写给你的信</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'

defineProps({
  opening: Boolean,
})

// 桌面端：信封随鼠标轻微 3D 倾斜（移动端无 hover，不影响）
const tiltX = ref(0)
const tiltY = ref(0)

function onTilt(e) {
  const r = e.currentTarget.getBoundingClientRect()
  const px = (e.clientX - r.left) / r.width - 0.5
  const py = (e.clientY - r.top) / r.height - 0.5
  tiltX.value = +(py * -10).toFixed(2)
  tiltY.value = +(px * 12).toFixed(2)
}
function resetTilt() {
  tiltX.value = 0
  tiltY.value = 0
}

// 打开信封时散出的人物照（活泼散射：各自飞向不同方向）
const photos = ['/media/734c7b.webp', '/media/b4ea5f.webp', '/media/e18ec0.webp']

// 每张的散射方向与节奏：横向偏移、纵向偏移、旋转、延迟
const scatter = [
  { tx: '-120px', ty: '-165px', rot: '-16deg', delay: '0.10s' },
  { tx: '0px', ty: '-210px', rot: '5deg', delay: '0.30s' },
  { tx: '120px', ty: '-165px', rot: '18deg', delay: '0.50s' },
]

function photoStyle(i) {
  const s = scatter[i]
  return {
    '--tx': s.tx,
    '--ty': s.ty,
    '--rot': s.rot,
    '--delay': s.delay,
  }
}
</script>

<style scoped>
.envelope-stage {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 18px;
  cursor: pointer;
  animation: float-soft 3.6s ease-in-out infinite;
  user-select: none;
  -webkit-tap-highlight-color: transparent;
}

/* 翻盖开始就停住漂浮，否则信封一边飘一边翻 */
.envelope-stage.opening {
  animation: none;
  cursor: default;
  pointer-events: none;
}

.env-holder {
  position: relative;
  display: flex;
  justify-content: center;
}

/* ===== 人物照：打开信封时散射飘出 ===== */
.burst-photo {
  position: absolute;
  left: 50%;
  top: 42%;
  width: 86px;
  height: 108px;
  object-fit: cover;
  border-radius: 8px;
  border: 3px solid #f7efdd;
  box-shadow: 0 10px 24px rgba(0, 0, 0, 0.5);
  opacity: 0;
  transform: translate(-50%, -50%) scale(0.3);
}

.opening .burst-photo {
  animation: photo-scatter 1.4s var(--ease-back) var(--delay) both;
}

@keyframes photo-scatter {
  0% {
    opacity: 0;
    transform: translate(-50%, -50%) scale(0.3) rotate(0deg);
  }
  65% {
    opacity: 1;
  }
  100% {
    opacity: 1;
    transform: translate(calc(-50% + var(--tx)), calc(-50% + var(--ty))) scale(1) rotate(var(--rot));
  }
}

.envelope-svg {
  position: relative;
  z-index: 1;
  width: min(320px, 76vw);
  filter: drop-shadow(0 18px 36px rgba(0, 0, 0, 0.45));
  transform: perspective(900px) translateY(var(--hover-y, 0)) scale(var(--hover-s, 1)) rotateX(var(--tilt-x, 0deg)) rotateY(var(--tilt-y, 0deg));
  transition: transform 0.25s var(--ease-out);
  /* rotateX 需要透视，否则翻盖只是被压扁 */
  perspective: 900px;
}

@media (hover: hover) {
  .envelope-stage:not(.opening):hover .envelope-svg {
    --hover-y: -6px;
    --hover-s: 1.02;
  }
}

.envelope-stage:not(.opening):active .envelope-svg {
  --hover-y: -2px;
  --hover-s: 0.99;
}

/* ===== 抽出的信纸：藏在信封后面，翻盖到一半时升起 ===== */
.letter-slip {
  position: absolute;
  z-index: 0;
  left: 50%;
  bottom: 6%;
  width: 60%;
  aspect-ratio: 5 / 6;
  border-radius: 3px 3px 2px 2px;
  background: linear-gradient(170deg, #fffdf8 0%, #f7efdd 100%);
  box-shadow: 0 10px 24px rgba(0, 0, 0, 0.4);
  opacity: 0;
  transform: translate(-50%, 0) scale(0.92);
  /* 信纸上的横线，避免是一块纯色板 */
  background-image:
    repeating-linear-gradient(
      to bottom,
      transparent 0 13px,
      rgba(122, 106, 126, 0.22) 13px 14px
    ),
    linear-gradient(170deg, #fffdf8 0%, #f7efdd 100%);
  background-position: 0 22px, 0 0;
  background-size: 74% 100%, 100% 100%;
  background-repeat: no-repeat;
}

.opening .letter-slip {
  animation: slip-out 1s var(--ease-out) 0.34s both;
}

@keyframes slip-out {
  0% {
    opacity: 0;
    transform: translate(-50%, 0) scale(0.92);
  }
  18% {
    opacity: 1;
  }
  72% {
    opacity: 1;
    transform: translate(-50%, -74%) scale(1) rotate(-1.5deg);
  }
  100% {
    opacity: 0;
    transform: translate(-50%, -104%) scale(1.05) rotate(-2.5deg);
  }
}

/* 信纸走后信封自己沉下去，交棒给下一幕 */
.opening .envelope-svg {
  animation: env-settle 0.55s var(--ease-in) 0.62s both;
}

@keyframes env-settle {
  to {
    transform: translateY(14px) scale(0.96);
    opacity: 0.55;
  }
}

/* ===== 封盖翻转 ===== */
.env-flap,
.seal {
  /* view-box：transform-origin 直接用 viewBox 坐标，对准折痕线 */
  transform-box: view-box;
  transform-origin: 160px 38px;
  transition: transform 0.65s var(--ease-in-out-strong);
}

.opening .env-flap,
.opening .seal {
  transform: rotateX(-178deg);
}

.flap-inner {
  opacity: 0;
  transition: opacity 0.4s ease 0.2s;
}

.opening .flap-inner {
  opacity: 1;
}

/* 火漆印在翻盖过程中先弹一下再随盖翻走 */
.seal {
  transition: transform 0.65s var(--ease-in-out-strong);
}

.opening .seal {
  animation: seal-pop 0.34s var(--ease-back) both;
}

@keyframes seal-pop {
  0% {
    opacity: 1;
  }
  40% {
    opacity: 1;
  }
  100% {
    opacity: 0;
  }
}

.hint {
  font-size: 15px;
  color: rgba(250, 246, 239, 0.88);
  letter-spacing: 2px;
  animation: twinkle 2.4s ease-in-out infinite;
  transition: opacity 0.3s ease, transform 0.3s var(--ease-in);
}

/* 淡出而不是直接消失，免得提示词在翻盖同帧突兀不见 */
.hint--gone {
  opacity: 0;
  transform: translateY(6px);
  animation: none;
}

@media (max-width: 480px) {
  .hint {
    font-size: 14px;
    letter-spacing: 1.5px;
  }

  .burst-photo {
    width: 66px;
    height: 84px;
  }
}
</style>
