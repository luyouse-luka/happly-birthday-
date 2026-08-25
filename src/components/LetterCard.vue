<template>
  <div class="letter-wrap">
    <div class="letter">
      <div class="letter-head">
        <svg viewBox="0 0 60 60" class="head-icon">
          <path d="M30 8 C30 8 12 22 12 36 C12 48 21 54 30 54 C39 54 48 48 48 36 C48 22 30 8 30 8 Z" fill="none" stroke="#c9a86a" stroke-width="2" />
          <path d="M20 42 L26 42 M34 42 L40 42" stroke="#c9a86a" stroke-width="2" stroke-linecap="round" />
        </svg>
        <p class="letter-head-text">TO · {{ config.name }}</p>
      </div>

      <div class="letter-body">
        <p class="dear hand">Dear {{ config.name }},</p>
        <p class="content">
          <span v-for="(ch, i) in typed" :key="i">{{ ch }}</span>
          <span v-if="typing" class="caret"></span>
        </p>
        <Transition name="fade">
          <div v-if="!typing" class="sign">
            <p class="sign-name hand">{{ config.sign }}</p>
            <p class="sign-date">{{ dateText }}</p>
          </div>
        </Transition>
      </div>
    </div>

    <button v-if="!typing" class="next-btn" @click="$emit('next')">
      读完啦，去点蜡烛许愿
      <svg viewBox="0 0 24 24" class="arrow"><path d="M5 12h14M13 6l6 6-6 6" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" /></svg>
    </button>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import config from '../config'

const emit = defineEmits(['next'])

const typed = ref('')
const typing = ref(true)

const fullText = computed(() => config.messages.join('\n\n'))

const dateText = new Date().toLocaleDateString('zh-CN', {
  year: 'numeric',
  month: 'long',
  day: 'numeric',
})

// 打字机效果：逐字显示
onMounted(() => {
  let i = 0
  const text = fullText.value
  const tick = () => {
    if (i < text.length) {
      // 一次吐 1~3 个字，模拟打字节奏
      typed.value = text.slice(0, (i += 1 + ((Math.random() * 2) | 0)))
      setTimeout(tick, 55 + ((Math.random() * 60) | 0))
    } else {
      typing.value = false
    }
  }
  setTimeout(tick, 500)
})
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
  background: #fffdf8;
  border-radius: 4px 14px 6px 12px;
  box-shadow:
    0 24px 60px rgba(0, 0, 0, 0.5),
    inset 0 0 0 1px rgba(201, 168, 106, 0.25);
  padding: 30px 34px 34px;
  position: relative;
  color: var(--ink);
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

.letter-head {
  display: flex;
  align-items: center;
  gap: 12px;
  padding-bottom: 16px;
  border-bottom: 1px solid rgba(201, 168, 106, 0.4);
}

.head-icon {
  width: 34px;
  height: 34px;
  flex-shrink: 0;
}

.letter-head-text {
  font-size: 13px;
  letter-spacing: 4px;
  color: var(--ink-soft);
}

.dear {
  margin-top: 22px;
  font-size: 30px;
  color: #6e3d4c;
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

.caret {
  display: inline-block;
  width: 2px;
  height: 1.05em;
  background: #b04a5e;
  margin-left: 2px;
  vertical-align: -0.15em;
  animation: twinkle 0.9s ease-in-out infinite;
}

.sign {
  margin-top: 26px;
  text-align: right;
}

.sign-name {
  font-size: 30px;
  color: #6e3d4c;
}

.sign-date {
  margin-top: 4px;
  font-size: 12.5px;
  color: var(--ink-soft);
  letter-spacing: 2px;
}

.fade-enter-active {
  transition: all 0.8s ease 0.2s;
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
  transition: all 0.25s ease;
}

.next-btn:hover {
  background: rgba(250, 246, 239, 0.16);
  border-color: rgba(250, 246, 239, 0.5);
  transform: translateY(-2px);
}

.arrow {
  width: 17px;
  height: 17px;
}

/* ===== 移动端 ===== */
@media (max-width: 480px) {
  .letter {
    padding: 24px 20px 28px;
    border-radius: 4px 12px 6px 10px;
  }

  .dear {
    font-size: 26px;
  }

  .content {
    font-size: 15.5px;
    line-height: 2;
  }

  .sign-name {
    font-size: 26px;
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
