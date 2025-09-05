<template>
  <a
    :href="href"
    ref="button"
    class="gsap-stroke-btn relative inline-flex items-center justify-center h-[70px] min-w-[276px] px-[66px] py-[24px] rounded-[10px] border border-[#0B42FF] bg-[#0B42FF] font-bold uppercase tracking-[0.12em] leading-none whitespace-nowrap overflow-hidden select-none focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white/40"
  >
    <span class="button__flair pointer-events-none absolute inset-0"></span>
    <span class="button__label relative z-[1] whitespace-nowrap text-white hover:text-black">{{
      label
    }}</span>
  </a>
</template>

<script setup lang="js">
import { ref, onMounted, onBeforeUnmount } from 'vue'
import { gsap } from 'gsap'

const props = defineProps({
  label: { type: String, default: 'Sign Up' },
  href: { type: String, default: '#signup' },
})

const button = ref(null)
let flair, xSet, ySet
let enterHandler, moveHandler, leaveHandler

function getXY(e, rect) {
  const x = e.clientX - rect.left
  const y = e.clientY - rect.top
  const xP = gsap.utils.clamp(0, 100, gsap.utils.mapRange(0, rect.width, 0, 100)(x))
  const yP = gsap.utils.clamp(0, 100, gsap.utils.mapRange(0, rect.height, 0, 100)(y))
  return { x: xP, y: yP }
}

onMounted(() => {
  const el = button.value
  flair = el.querySelector('.button__flair')

  xSet = gsap.quickSetter(flair, 'xPercent')
  ySet = gsap.quickSetter(flair, 'yPercent')

  gsap.set(flair, { scale: 0, transformOrigin: '0 0' })

  const noHover = !window.matchMedia?.('(hover: hover)').matches
  const reduce = window.matchMedia?.('(prefers-reduced-motion: reduce)').matches
  if (noHover || reduce) return

  enterHandler = (e) => {
    const rect = el.getBoundingClientRect()
    const { x, y } = getXY(e, rect)
    xSet(x)
    ySet(y)
    gsap.to(flair, { scale: 1, duration: 0.4, ease: 'power2.out' })
  }

  moveHandler = (e) => {
    const rect = el.getBoundingClientRect()
    const { x, y } = getXY(e, rect)
    gsap.to(flair, { xPercent: x, yPercent: y, duration: 0.4, ease: 'power2' })
  }

  leaveHandler = (e) => {
    const rect = el.getBoundingClientRect()
    const { x, y } = getXY(e, rect)
    const xOut = x > 90 ? x + 20 : x < 10 ? x - 20 : x
    const yOut = y > 90 ? y + 20 : y < 10 ? y - 20 : y
    gsap.killTweensOf(flair)
    gsap.to(flair, { xPercent: xOut, yPercent: yOut, scale: 0, duration: 0.3, ease: 'power2.out' })
  }

  el.addEventListener('pointerenter', enterHandler)
  el.addEventListener('pointermove', moveHandler)
  el.addEventListener('pointerleave', leaveHandler)
})

onBeforeUnmount(() => {
  const el = button.value
  if (!el) return
  if (enterHandler) el.removeEventListener('pointerenter', enterHandler)
  if (moveHandler) el.removeEventListener('pointermove', moveHandler)
  if (leaveHandler) el.removeEventListener('pointerleave', leaveHandler)
})
</script>

<style scoped lang="scss">
.gsap-stroke-btn {
  border-radius: 10px;

  .button__flair {
    transform: scale(0);
    transform-origin: 0 0;
    will-change: transform;

    &::before {
      content: '';
      position: absolute;
      inset: 0;
      width: 170%;
      aspect-ratio: 1 / 1;
      background: #fff;
      border-radius: 50%;
      transform: translate(-50%, -50%);
      left: 0;
      top: 0;
    }
  }

  @media (hover: hover) {
    &:hover .button__label {
      color: #000;
      transition: color 0.15s cubic-bezier(0.77, 0, 0.175, 1);
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .button__flair {
      display: none;
    }
  }
}
</style>
