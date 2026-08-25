<template>
  <div class="cake-scene" :class="state">
    <!-- 点燃后的暖光光晕 -->
    <div class="glow-halo" aria-hidden="true"></div>

    <!-- Fluent 3D 蛋糕（微软开源素材，MIT 许可） -->
    <div class="cake-art" v-html="cakeSvg"></div>

    <!-- 状态按钮 -->
    <button v-if="state === 'unlit'" class="blow-btn lit-btn" @click="light">
      <svg viewBox="0 0 24 24" class="wind-icon"><path d="M12 2s5 6.2 5 11a5 5 0 0 1-10 0c0-1.6.7-3 1.8-4.2M12 13a2 2 0 0 0 2-2" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" /></svg>
      点燃蜡烛
    </button>
    <button v-else-if="state === 'lit'" class="blow-btn" @click="blow">
      <svg viewBox="0 0 24 24" class="wind-icon"><path d="M3 8h9a3 3 0 1 0-3-3M3 12h13a3 3 0 1 1-3 3M3 16h6" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" /></svg>
      许个愿，吹灭蜡烛
    </button>
    <button v-else class="again-btn" @click="reset">
      <svg viewBox="0 0 24 24" class="wind-icon"><path d="M4 4v6h6M20 20v-6h-6M4.6 9.5A8 8 0 0 1 18.9 6M19.4 14.5A8 8 0 0 1 5.1 18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" /></svg>
      再点一次蜡烛
    </button>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import cakeRaw from '../assets/media/fluent-emoji-birthday-cake.svg?raw'

const emit = defineEmits(['blow', 'reset'])

// unlit（未点燃）→ lit（已点燃）→ blown（已吹灭）
const state = ref('unlit')

// 把素材中的每根蜡烛（烛身 + 光晕 + 外焰 + 内焰）包裹成独立组，便于放大
function wrapCandle(s, startId, endId, cls) {
  // 定位到 <path 标签开始处（而不是 fill 属性处），保证 <g> 插入在标签外
  const fillPos = s.indexOf(`fill="url(#${startId})"`)
  const startPos = s.lastIndexOf('<path', fillPos)
  const endPos = s.indexOf(`fill="url(#${endId})"`)
  const closePos = s.indexOf('/>', endPos) + 2
  return (
    s.slice(0, startPos) +
    `<g class="candle-group ${cls}">` +
    s.slice(startPos, closePos) +
    '</g>' +
    s.slice(closePos)
  )
}

// 给素材里的 6 个火焰元素（3 外焰 + 3 内焰）加上类名，并注入烟雾元素
const cakeSvg = computed(() => {
  let s = cakeRaw
  // 倒序包裹，避免插入后索引偏移
  s = wrapCandle(s, 'iEVUj3d', 'iVwHNDm', 'candle-3')
  s = wrapCandle(s, 'isAUmRb', 'i8MevbN', 'candle-2')
  s = wrapCandle(s, 'iy70rYc', 'iZTVVLk', 'candle-1')

  const flames = [
    ['i3VsFtd', 'flame-1 flame-outer'],
    ['iZTVVLk', 'flame-1 flame-inner'],
    ['iAjaDcb', 'flame-2 flame-outer'],
    ['i8MevbN', 'flame-2 flame-inner'],
    ['iFV6Gdb', 'flame-3 flame-outer'],
    ['iVwHNDm', 'flame-3 flame-inner'],
  ]
  for (const [id, cls] of flames) {
    s = s.replace(`fill="url(#${id})"`, `class="${cls}" fill="url(#${id})"`)
  }
  const smoke =
    '<circle class="smoke smoke-1" cx="10.1" cy="-3.6" r="1.1" fill="#9b93a5" opacity="0"/>' +
    '<circle class="smoke smoke-2" cx="16.6" cy="-3.6" r="1.1" fill="#9b93a5" opacity="0"/>' +
    '<circle class="smoke smoke-3" cx="23.1" cy="-3.6" r="1.1" fill="#9b93a5" opacity="0"/>'
  s = s.replace('</defs></g></svg>', `</defs>${smoke}</g></svg>`)
  return s
})

function light() {
  state.value = 'lit'
}

function blow() {
  state.value = 'blown'
  emit('blow')
}

function reset() {
  state.value = 'unlit'
  emit('reset')
}
</script>

<style scoped>
.cake-scene {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 34px;
  position: relative;
}

.cake-art :deep(svg) {
  width: min(320px, 78vw);
  height: auto;
  filter: drop-shadow(0 22px 40px rgba(0, 0, 0, 0.45));
  animation: fade-in-cake 0.9s ease-out both, float-soft 4.5s ease-in-out 0.9s infinite;
}

@keyframes fade-in-cake {
  from {
    opacity: 0;
    transform: translateY(24px) scale(0.94);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

/* 暖光光晕 */
.glow-halo {
  position: absolute;
  top: 12%;
  width: 340px;
  height: 340px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(255, 209, 102, 0.4) 0%, rgba(255, 184, 78, 0.14) 45%, transparent 70%);
  opacity: 0;
  transition: opacity 0.8s ease;
  pointer-events: none;
}

.lit .glow-halo {
  opacity: 1;
  animation: halo-pulse 2.6s ease-in-out infinite;
}

@keyframes halo-pulse {
  0%, 100% { transform: scale(1); opacity: 0.75; }
  50% { transform: scale(1.12); opacity: 1; }
}

/* ===== 按钮 ===== */
.blow-btn {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 14px 34px;
  font-size: 16px;
  letter-spacing: 2px;
  color: #2b2135;
  background: linear-gradient(100deg, #ffd166, #ffb84e);
  border: none;
  border-radius: 999px;
  box-shadow: 0 10px 30px rgba(255, 209, 102, 0.35);
  transition: all 0.22s ease;
  font-weight: 600;
}

.blow-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 14px 38px rgba(255, 209, 102, 0.5);
}

.blow-btn:active {
  transform: scale(0.96);
}

.lit-btn {
  background: linear-gradient(100deg, #ff9ab8, #d86088);
  box-shadow: 0 10px 30px rgba(255, 107, 157, 0.4);
}

.lit-btn:hover {
  box-shadow: 0 14px 38px rgba(255, 107, 157, 0.55);
}

.again-btn {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 14px 30px;
  font-size: 15px;
  letter-spacing: 1px;
  color: rgba(250, 246, 239, 0.9);
  background: transparent;
  border: 1px solid rgba(250, 246, 239, 0.35);
  border-radius: 999px;
  transition: all 0.22s ease;
  font-weight: 600;
}

.again-btn:hover {
  border-color: rgba(250, 246, 239, 0.65);
  transform: translateY(-2px);
}

.wind-icon {
  width: 19px;
  height: 19px;
}

@media (max-width: 380px) {
  .blow-btn {
    padding: 12px 26px;
    font-size: 15px;
  }
}
</style>

<!-- v-html 注入的内容无 scope 属性，用非 scoped 样式控制火焰动画 -->
<style>
/* ===== 蜡烛组：从底部放大，让蜡烛与蛋糕比例更协调 ===== */
.cake-art .candle-group {
  transform-box: fill-box;
  transform-origin: 50% 100%;
  transform: scale(1.5);
}

/* ===== 火焰默认（未点燃）：隐藏 ===== */
.cake-art .flame-outer,
.cake-art .flame-inner {
  opacity: 0;
  transform-box: fill-box;
  transform-origin: 50% 88%;
}

/* ===== 点燃：弹性燃起 + 持续摇曳 ===== */
.lit .cake-art .flame-outer {
  animation:
    light-up 0.65s cubic-bezier(0.34, 1.56, 0.64, 1) both,
    flicker-outer 0.42s ease-in-out 0.65s infinite alternate;
}

.lit .cake-art .flame-inner {
  animation:
    light-up 0.65s cubic-bezier(0.34, 1.56, 0.64, 1) both,
    flicker-inner 0.5s ease-in-out 0.65s infinite alternate;
}

@keyframes light-up {
  0% {
    opacity: 0;
    transform: translateY(30%) scale(0.1);
  }
  45% {
    opacity: 1;
    transform: translateY(0) scale(1.35);
  }
  70% {
    transform: scale(0.9);
  }
  100% {
    opacity: 1;
    transform: scale(1);
  }
}

@keyframes flicker-outer {
  from { transform: rotate(-4deg) scale(0.95); }
  to { transform: rotate(4.5deg) scale(1.07); }
}

@keyframes flicker-inner {
  from { transform: rotate(-2.5deg) scale(0.93); }
  to { transform: rotate(3deg) scale(1.05); }
}

/* ===== 吹灭：收缩熄灭 + 冒烟 ===== */
.blown .cake-art .flame-outer,
.blown .cake-art .flame-inner {
  animation: blow-out 0.4s ease-in forwards;
}

@keyframes blow-out {
  to {
    opacity: 0;
    transform: translateY(8%) scale(0.12);
  }
}

.cake-art .smoke {
  transform-box: fill-box;
}

.blown .cake-art .smoke {
  animation: smoke-rise 2s ease-out forwards;
}

@keyframes smoke-rise {
  0% {
    opacity: 0.55;
    transform: translateY(0) scale(0.5);
  }
  100% {
    opacity: 0;
    transform: translateY(-320%) scale(3);
  }
}
</style>
