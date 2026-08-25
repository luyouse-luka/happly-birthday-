<template>
  <div class="cake-scene" :class="state">
    <!-- 点燃后的暖光光晕：外层负责淡入，内层负责脉动 -->
    <div class="glow-halo" aria-hidden="true"><span class="glow-core"></span></div>

    <!-- Fluent 3D 蛋糕（微软开源素材，MIT 许可） -->
    <div class="cake-art" v-html="cakeSvg"></div>

    <!-- 状态按钮 -->
    <Transition name="btn-swap" mode="out-in">
      <button v-if="state === 'unlit'" key="unlit" class="blow-btn lit-btn" @click="light">
      <svg viewBox="0 0 24 24" class="wind-icon"><path d="M12 2s5 6.2 5 11a5 5 0 0 1-10 0c0-1.6.7-3 1.8-4.2M12 13a2 2 0 0 0 2-2" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" /></svg>
        点燃蜡烛
      </button>
      <button v-else-if="state === 'lit'" key="lit" class="blow-btn" @click="blow">
      <svg viewBox="0 0 24 24" class="wind-icon"><path d="M3 8h9a3 3 0 1 0-3-3M3 12h13a3 3 0 1 1-3 3M3 16h6" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" /></svg>
        许个愿，吹灭蜡烛
      </button>
      <button v-else key="blown" class="again-btn" @click="reset">
      <svg viewBox="0 0 24 24" class="wind-icon"><path d="M4 4v6h6M20 20v-6h-6M4.6 9.5A8 8 0 0 1 18.9 6M19.4 14.5A8 8 0 0 1 5.1 18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" /></svg>
        再点一次蜡烛
      </button>
    </Transition>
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
  // 烛焰被 candle-group 放大 1.5 倍后顶端在 y≈-2，烟就从那里起
  const smoke =
    '<circle class="smoke smoke-1" cx="10.1" cy="-1.6" r="1" fill="#9b93a5" opacity="0"/>' +
    '<circle class="smoke smoke-2" cx="16.6" cy="-1.6" r="1" fill="#9b93a5" opacity="0"/>' +
    '<circle class="smoke smoke-3" cx="23.1" cy="-1.6" r="1" fill="#9b93a5" opacity="0"/>'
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

.cake-art {
  /* 火焰溢出 svg 盒顶约 55px（实测），留出常驻空间，
     常驻而非按状态加，点燃时才不会跳位 */
  padding-top: 56px;
}

.cake-art :deep(svg) {
  width: min(252px, 62vw);
  height: auto;
  /* candle-group 放大后火焰顶端在 viewBox 之外，不放开就被裁成平顶，烟也看不见 */
  overflow: visible;
  filter: drop-shadow(0 22px 40px rgba(0, 0, 0, 0.45));
  animation: fade-in-cake 0.9s var(--ease-out) both;
  transition: filter 0.7s ease;
}

/* 点燃后蛋糕本身也被烛光照亮一点 */
.lit .cake-art {
  /* 火焰溢出 svg 盒顶约 55px（实测），留出常驻空间，
     常驻而非按状态加，点燃时才不会跳位 */
  padding-top: 56px;
}

.cake-art :deep(svg) {
  filter: drop-shadow(0 22px 40px rgba(0, 0, 0, 0.45)) drop-shadow(0 0 22px rgba(255, 184, 78, 0.4))
    brightness(1.06);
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

/* 被吹到的那一下：蛋糕轻轻晃一晃 */
.blown .cake-art {
  animation: cake-nudge 0.55s var(--ease-out);
}

@keyframes cake-nudge {
  0% {
    transform: translateX(0) rotate(0);
  }
  25% {
    transform: translateX(4px) rotate(0.7deg);
  }
  55% {
    transform: translateX(-3px) rotate(-0.5deg);
  }
  100% {
    transform: translateX(0) rotate(0);
  }
}

/* ===== 暖光光晕 =====
   外层只做淡入淡出，内层单独跑脉动。
   两者写在同一元素上时，animation 的关键帧会压掉 transition，淡入就没了。 */
.glow-halo {
  position: absolute;
  top: 22%;
  width: 270px;
  height: 270px;
  opacity: 0;
  transition: opacity 0.75s ease;
  pointer-events: none;
}

.glow-core {
  display: block;
  width: 100%;
  height: 100%;
  border-radius: 50%;
  background: radial-gradient(
    circle,
    rgba(255, 209, 102, 0.42) 0%,
    rgba(255, 184, 78, 0.15) 45%,
    transparent 70%
  );
  transform: scale(0.86);
  transition: transform 0.75s var(--ease-out);
}

.lit .glow-halo {
  opacity: 1;
}

.lit .glow-core {
  animation: halo-pulse 2.6s ease-in-out 0.75s infinite;
  transform: scale(1);
}

/* 吹灭时光晕要比蜡烛稍快收掉，不然烛火没了光还亮着 */
.blown .glow-halo {
  transition: opacity 0.4s ease;
}

@keyframes halo-pulse {
  0%,
  100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.13);
  }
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
  transition: transform var(--t-base) var(--ease-out), box-shadow var(--t-base) ease;
  font-weight: 600;
}

@media (hover: hover) {
  .blow-btn:hover {
    transform: translateY(-3px);
    box-shadow: 0 14px 38px rgba(255, 209, 102, 0.5);
  }

  .lit-btn:hover {
    box-shadow: 0 14px 38px rgba(255, 107, 157, 0.55);
  }

  .again-btn:hover {
    border-color: rgba(250, 246, 239, 0.65);
    transform: translateY(-2px);
  }
}

/* 保留 hover 的位移再叠按下，避免按下瞬间弹回原位 */
.blow-btn:active {
  transform: translateY(-1px) scale(0.97);
  transition-duration: var(--t-fast);
}

.lit-btn {
  background: linear-gradient(100deg, #ff9ab8, #d86088);
  box-shadow: 0 10px 30px rgba(255, 107, 157, 0.4);
}

/* 未点燃时按钮呼吸一下，提示这里可以点。
   呼吸必须画在伪元素上：无限动画挂在按钮本身会让 Vue 的 Transition
   按 animation 计时去等 animationend，而 infinite 永远等不到，
   out-in 的离场就永久挂起、新按钮再也进不来。 */
.blow-btn {
  position: relative;
  isolation: isolate;
}

.lit-btn::after {
  content: '';
  position: absolute;
  inset: 0;
  z-index: -1;
  border-radius: inherit;
  box-shadow: 0 10px 30px rgba(255, 107, 157, 0.4);
  animation: btn-breathe 2.8s ease-in-out infinite;
  pointer-events: none;
}

@keyframes btn-breathe {
  0%,
  100% {
    box-shadow: 0 10px 30px rgba(255, 107, 157, 0.4);
    opacity: 0.9;
  }
  50% {
    box-shadow: 0 14px 42px rgba(255, 107, 157, 0.66);
    opacity: 1;
  }
}

/* 双保险：过渡期间宿主元素上不得有任何动画干扰计时 */
.btn-swap-enter-active,
.btn-swap-leave-active {
  animation: none !important;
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
  transition: transform var(--t-base) var(--ease-out), border-color var(--t-base) ease;
  font-weight: 600;
}

.again-btn:active {
  transform: translateY(0) scale(0.97);
  transition-duration: var(--t-fast);
}

/* 按钮换挡：旧的先退，新的再进 */
.btn-swap-enter-active {
  transition: opacity 0.26s ease, transform 0.32s var(--ease-back);
}
.btn-swap-leave-active {
  transition: opacity 0.16s ease, transform 0.16s var(--ease-in);
}
.btn-swap-enter-from {
  opacity: 0;
  transform: translateY(10px) scale(0.94);
}
.btn-swap-leave-to {
  opacity: 0;
  transform: translateY(-6px) scale(0.97);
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
/* ===== 蜡烛组：从底部放大 =====
   非等比：scaleX 缩小让蜡烛更细，scaleY 保持 2 让长度不变。
   （吹灭时火焰的 rotate 会有轻微斜切，但很短暂，可接受。） */
.cake-art .candle-group {
  transform-box: fill-box;
  transform-origin: 50% 100%;
  transform: scale(1.5, 2);
}

/* ===== 火焰默认（未点燃）：隐藏 =====
   独立 scale 让火焰整体小一点，不占用 transform（动画要用）。 */
.cake-art .flame-outer,
.cake-art .flame-inner {
  opacity: 0;
  transform-box: fill-box;
  transform-origin: 50% 88%;
  scale: 0.75;
}

/* ===== 点燃：三根蜡烛错峰燃起，再各自摇曳 ===== */
.lit .cake-art .flame-outer {
  animation:
    light-up 0.6s cubic-bezier(0.34, 1.56, 0.64, 1) both,
    flicker-outer 1.15s ease-in-out infinite alternate;
}

.lit .cake-art .flame-inner {
  animation:
    light-up 0.6s cubic-bezier(0.34, 1.56, 0.64, 1) both,
    flicker-inner 1.45s ease-in-out infinite alternate;
}

/* 逐根点着，比三根同时亮更像真的被点燃 */
.lit .cake-art .flame-1 {
  animation-delay: 0s, 0.6s;
}
.lit .cake-art .flame-2 {
  animation-delay: 0.16s, 0.76s;
}
.lit .cake-art .flame-3 {
  animation-delay: 0.32s, 0.92s;
}

@keyframes light-up {
  0% {
    opacity: 0;
    transform: translateY(30%) scale(0.1);
  }
  45% {
    opacity: 1;
    transform: translateY(0) scale(1.18);
  }
  70% {
    transform: scale(0.96);
  }
  100% {
    opacity: 1;
    transform: scale(1);
  }
}

/* 只让火苗高度轻微呼吸。旋转和位移会读成「乱扭」，
   而且旋转在放大过的父坐标系里更显眼。 */
@keyframes flicker-outer {
  from {
    transform: scaleY(0.985) scaleX(1.005);
    opacity: 0.94;
  }
  to {
    transform: scaleY(1.035) scaleX(0.995);
    opacity: 1;
  }
}

@keyframes flicker-inner {
  from {
    transform: scaleY(0.99);
    opacity: 0.96;
  }
  to {
    transform: scaleY(1.025);
    opacity: 1;
  }
}

/* ===== 吹灭：被吹歪 → 缩灭，三根依次 ===== */
.blown .cake-art .flame-outer,
.blown .cake-art .flame-inner {
  animation: blow-out 0.42s ease-in forwards;
}

.blown .cake-art .flame-1 {
  animation-delay: 0s;
}
.blown .cake-art .flame-2 {
  animation-delay: 0.07s;
}
.blown .cake-art .flame-3 {
  animation-delay: 0.14s;
}

@keyframes blow-out {
  0% {
    opacity: 1;
  }
  35% {
    opacity: 0.9;
    transform: rotate(12deg) translateX(0.6px) scale(0.86, 1.08);
  }
  100% {
    opacity: 0;
    transform: rotate(16deg) translateY(8%) scale(0.12);
  }
}

.cake-art .smoke {
  transform-box: fill-box;
}

.blown .cake-art .smoke {
  animation: smoke-rise 2.2s ease-out forwards;
}

/* 烟跟着各自那根蜡烛灭的时间起 */
.blown .cake-art .smoke-1 {
  animation-delay: 0.3s;
}
.blown .cake-art .smoke-2 {
  animation-delay: 0.37s;
}
.blown .cake-art .smoke-3 {
  animation-delay: 0.44s;
}

@keyframes smoke-rise {
  0% {
    opacity: 0;
    transform: translateY(0) scale(0.5);
  }
  18% {
    opacity: 0.5;
  }
  100% {
    opacity: 0;
    transform: translateY(-260%) translateX(22%) scale(2.6);
  }
}
</style>
