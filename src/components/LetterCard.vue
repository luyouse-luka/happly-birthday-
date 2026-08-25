<template>
  <div class="letter-wrap">
    <div class="letter" :class="{ 'letter--typing': typing }" @click="skip">
      <div class="letter-body">
        <p class="content" :class="{ 'content--instant': instant }"><span
            v-for="(c, i) in chars"
            :key="i"
            :class="charClass(i)"
          >{{ c }}</span><span v-if="typing" class="caret"></span></p>
        <Transition name="fade">
          <div v-if="!typing" class="sign">
            <p class="sign-name"><span class="sign-prefix">{{ signPrefix }}</span><span class="sign-em">{{ signEm }}</span></p>
            <p class="sign-date">{{ dateText }}</p>
            <div class="cat-seal" aria-hidden="true"><img src="/media/51d03b.webp" alt="" /></div>
          </div>
        </Transition>
      </div>
    </div>

    <Transition name="rise">
      <button v-if="!typing" class="next-btn" @click="$emit('next')">
        读完啦，去点蜡烛许愿
        <svg viewBox="0 0 24 24" class="arrow"><path d="M5 12h14M13 6l6 6-6 6" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" /></svg>
      </button>
    </Transition>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, computed } from 'vue'
import config from '../config'

const emit = defineEmits(['next'])

const chars = ref([])
const typing = ref(true)
// 跳过时一次性灌入，此时要关掉逐字动画，否则整段一起闪
const instant = ref(false)

const fullText = computed(() => config.messages.join('\n\n'))

// 正文里的强调词（加粗放大变色）
const em = config.highlight || ''
const emStart = computed(() => fullText.value.indexOf(em))
function charClass(i) {
  return i >= emStart.value && i < emStart.value + em.length ? 'ch ch--em' : 'ch'
}

// 落款拆分出强调词
const signEm = config.signHighlight || ''
const signPrefix = config.sign.slice(0, config.sign.indexOf(signEm))

const dateText = new Date().toLocaleDateString('zh-CN', {
  year: 'numeric',
  month: 'long',
  day: 'numeric',
})

let timer = 0

// 流式推进：一次一个字，快而连续，每个字自己淡入
onMounted(() => {
  let i = 0
  const text = fullText.value
  const tick = () => {
    if (!typing.value) return
    if (i < text.length) {
      chars.value.push(text[i])
      i++
      const prev = text[i - 1]
      // 标点和段落处停一拍，读起来才有句读
      const pause = '，。！？、；：'.includes(prev) ? 190 : prev === '\n' ? 90 : 0
      timer = setTimeout(tick, 18 + ((Math.random() * 16) | 0) + pause)
    } else {
      typing.value = false
    }
  }
  timer = setTimeout(tick, 420)
})

onBeforeUnmount(() => clearTimeout(timer))

// 点一下直接看全文，不必等流完
function skip() {
  if (!typing.value) return
  clearTimeout(timer)
  instant.value = true
  chars.value = [...fullText.value]
  typing.value = false
}
</script>

<style scoped>
.letter-wrap {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 30px;
}

.letter {
  width: min(480px, 90vw);
  /* 暖色纸面 + 左上光照，比纯白更有纸张质感 */
  background:
    radial-gradient(circle at 18% 12%, rgba(255, 255, 255, 0.85), transparent 52%),
    linear-gradient(160deg, #fffcf3 0%, #fcf6e9 48%, #f5ecd8 100%);
  border-radius: 4px 14px 6px 12px;
  box-shadow:
    0 24px 60px rgba(0, 0, 0, 0.5),
    inset 0 1px 0 rgba(255, 255, 255, 0.5),
    inset 0 0 0 1px rgba(201, 168, 106, 0.25);
  padding: 30px 34px 34px;
  position: relative;
  color: var(--ink);
  transform-origin: 50% 0;
  animation: letter-land 0.8s var(--ease-out) 0.06s both;
}

/* 上一幕信纸往上飘出画面，这里从上方放大落定，两幕接上 */
@keyframes letter-land {
  from {
    opacity: 0;
    transform: translateY(-30px) scale(0.9) rotate(-1.6deg);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1) rotate(0);
  }
}

.letter--typing {
  cursor: pointer;
}

/* 撕边效果（位于卡片外缘，不影响正文） */
.letter::before {
  content: '';
  position: absolute;
  left: 0;
  right: 0;
  bottom: -8px;
  height: 10px;
  background: #fffdf8;
  clip-path: polygon(0 0, 4% 55%, 9% 10%, 15% 60%, 21% 8%, 27% 52%, 33% 12%, 39% 58%, 45% 6%, 51% 55%, 57% 10%, 63% 60%, 69% 8%, 75% 52%, 81% 12%, 87% 58%, 93% 6%, 100% 50%, 100% 100%, 0 100%);
  filter: drop-shadow(0 8px 10px rgba(0, 0, 0, 0.25));
}

.content {
  margin-top: 14px;
  font-size: 17px;
  line-height: 2.1;
  white-space: pre-wrap;
  word-break: break-word;
  color: #2a2330;
  font-weight: 500;
}

/* 逐字淡入。用 opacity 而不是 filter：filter 会让 inline 元素
   建立层叠上下文，行内换行会跟着出问题。 */
.ch {
  animation: stream-in 0.34s ease both;
}

/* 强调词：加粗放大变色 */
.ch--em {
  font-weight: 700;
  font-size: 1.45em;
  color: var(--gold);
}

@keyframes stream-in {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.content--instant .ch {
  animation: none;
}

.caret {
  display: inline-block;
  width: 2px;
  height: 1.05em;
  background: #b04a5e;
  margin-left: 2px;
  vertical-align: -0.15em;
  animation: caret-pulse 1.1s ease-in-out infinite;
}

@keyframes caret-pulse {
  0%,
  100% {
    opacity: 0.28;
  }
  50% {
    opacity: 1;
  }
}

.sign {
  margin-top: 26px;
  text-align: right;
  position: relative;
}

.sign-name {
  font-size: 17px;
  color: #6e3d4c;
  position: relative;
  z-index: 1;
  line-height: 1.9;
}

.sign-prefix {
  font-size: 0.88em;
  color: var(--ink-soft);
  letter-spacing: 1px;
}

.sign-em {
  font-weight: 700;
  font-size: 1.45em;
  color: var(--gold);
  margin-left: 4px;
}

/* 小猫圆形印戳：盖在落款日期上面 */
.cat-seal {
  position: absolute;
  right: -14px;
  bottom: -48px;
  width: 72px;
  height: 72px;
  z-index: 0;
  border-radius: 50%;
  overflow: hidden;
  border: 3px solid #a03a4e;
  box-shadow: 0 6px 16px rgba(0, 0, 0, 0.35), inset 0 0 0 2px rgba(247, 239, 221, 0.5);
  transform: rotate(10deg);
  animation: seal-stamp 0.5s var(--ease-back) 0.4s both;
  pointer-events: none;
}

.cat-seal img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

/* 盖章：由大而小、带一点旋转地“啪”一下盖上去 */
@keyframes seal-stamp {
  0% {
    opacity: 0;
    transform: rotate(10deg) scale(2.4);
  }
  55% {
    opacity: 1;
  }
  100% {
    opacity: 1;
    transform: rotate(10deg) scale(1);
  }
}

.sign-date {
  margin-top: 4px;
  font-size: 12.5px;
  color: var(--ink-soft);
  letter-spacing: 2px;
  position: relative;
  z-index: 1;
}

.fade-enter-active {
  transition: opacity 0.8s ease 0.2s, transform 0.8s var(--ease-out) 0.2s;
}
.fade-enter-from {
  opacity: 0;
  transform: translateY(12px);
}

.next-btn {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 13px 30px;
  font-size: 15.5px;
  letter-spacing: 1px;
  color: var(--paper);
  background: rgba(250, 246, 239, 0.08);
  border: 1px solid rgba(250, 246, 239, 0.28);
  border-radius: 999px;
  backdrop-filter: blur(8px);
  transition: background var(--t-base) ease, border-color var(--t-base) ease,
    transform var(--t-base) var(--ease-out);
}

@media (hover: hover) {
  .next-btn:hover {
    background: rgba(250, 246, 239, 0.16);
    border-color: rgba(250, 246, 239, 0.5);
    transform: translateY(-2px);
  }

  .next-btn:hover .arrow {
    transform: translateX(3px);
  }
}

.next-btn:active {
  transform: translateY(0) scale(0.98);
  transition-duration: var(--t-fast);
}

/* 打完字按钮才升起来 */
.rise-enter-active {
  transition: opacity 0.45s ease, transform 0.55s var(--ease-back);
}
.rise-enter-from {
  opacity: 0;
  transform: translateY(16px) scale(0.94);
}

.arrow {
  width: 17px;
  height: 17px;
  transition: transform var(--t-base) var(--ease-out);
}

/* ===== 移动端 ===== */
@media (max-width: 480px) {
  .letter {
    padding: 24px 20px 28px;
    border-radius: 4px 12px 6px 10px;
  }

  .content {
    font-size: 15.5px;
    line-height: 2;
  }

  .sign-name {
    font-size: 26px;
  }

  .cat-seal {
    width: 58px;
    height: 58px;
    bottom: -40px;
    right: -10px;
  }

  .next-btn {
    padding: 12px 24px;
    font-size: 14.5px;
    letter-spacing: 0.5px;
  }

  .letter-wrap {
    gap: 24px;
  }
}
</style>
