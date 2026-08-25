<template>
  <div class="envelope-stage" :class="{ opening }">
    <svg
      class="envelope-svg"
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

    <p v-if="!opening" class="hint">点开信封，有写给你的信</p>
  </div>
</template>

<script setup>
defineProps({
  opening: Boolean,
})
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

.envelope-svg {
  width: min(320px, 76vw);
  filter: drop-shadow(0 18px 36px rgba(0, 0, 0, 0.45));
  transition: transform 0.3s ease;
}

.envelope-stage:hover .envelope-svg {
  transform: translateY(-6px) scale(1.02);
}

/* 封盖翻转动画 */
.env-flap {
  transform-origin: 160px 38px;
  transition: transform 0.65s cubic-bezier(0.65, 0, 0.35, 1);
  transform-box: fill-box;
}

.opening .env-flap {
  transform: rotateX(-178deg);
}

.flap-inner {
  opacity: 0;
  transition: opacity 0.4s ease 0.2s;
}

.opening .flap-inner {
  opacity: 1;
}

/* 火漆印随封盖一起翻开 */
.seal {
  transform-origin: 160px 38px;
  transition: transform 0.65s cubic-bezier(0.65, 0, 0.35, 1);
  transform-box: fill-box;
}

.opening .seal {
  transform: rotateX(-178deg);
}

.hint {
  font-size: 15px;
  color: rgba(250, 246, 239, 0.88);
  letter-spacing: 2px;
  animation: twinkle 2.4s ease-in-out infinite;
}

@media (max-width: 480px) {
  .hint {
    font-size: 14px;
    letter-spacing: 1.5px;
  }
}
</style>
