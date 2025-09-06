<template>
  <div class="hidden lg:block">
    <a
        ref="btn"
        aria-label="Try for free"
        class="absolute  right-[161px] bottom-[57px] lg:!right-[120px] lg:!bottom-[48px] md:!right-[56px] md:!bottom-[40px] md:!w-[128px] md:!h-[128px] grid place-items-center w-[145px] h-[145px] rounded-full bg-[#2E59E7] hover:bg-[#2850CD] text-white text-[12px] font-semibold uppercase tracking-[0.12em] whitespace-nowrap transform-gpu transition-transform duration-200 ease-out focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white/60 focus-visible:ring-offset-2 focus-visible:ring-offset-black"
    >
      Try for free
    </a>
  </div>

</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import { gsap } from 'gsap'

const btn = ref(null)
let enter, move, leave

const MAX_OFFSET = 18
const ROT_FACTOR = 0.12

onMounted(() => {
  const el = btn.value
  if (!el) return

  const noHover = !window.matchMedia?.('(hover: hover)').matches
  const reduce = window.matchMedia?.('(prefers-reduced-motion: reduce)').matches
  if (noHover || reduce) return

  gsap.set(el, { x: 0, y: 0, rotate: 0 })

  const getTarget = (e) => {
    const r = el.getBoundingClientRect()
    const cx = r.left + r.width / 2
    const cy = r.top + r.height / 2
    const dx = e.clientX - cx
    const dy = e.clientY - cy

    const dist = Math.hypot(dx, dy) || 1
    const k = Math.min(MAX_OFFSET, dist) / dist
    return { x: dx * k, y: dy * k }
  }

  enter = (e) => {
    const { x, y } = getTarget(e)
    gsap.to(el, { x, y, rotate: x * ROT_FACTOR, duration: 0.28, ease: 'power3.out' })
  }

  move = (e) => {
    const { x, y } = getTarget(e)
    gsap.to(el, { x, y, rotate: x * ROT_FACTOR, duration: 0.28, ease: 'power3.out' })
  }

  leave = () => {
    gsap.to(el, { x: 0, y: 0, rotate: 0, duration: 0.35, ease: 'power2.out' })
  }

  el.addEventListener('pointerenter', enter)
  el.addEventListener('pointermove', move)
  el.addEventListener('pointerleave', leave)
})

onBeforeUnmount(() => {
  const el = btn.value
  if (!el) return
  if (enter) el.removeEventListener('pointerenter', enter)
  if (move) el.removeEventListener('pointermove', move)
  if (leave) el.removeEventListener('pointerleave', leave)
})
</script>

<style scoped>
a {
  will-change: transform;
}
@media (prefers-reduced-motion: reduce) {
  a {
    transition: none !important;
    transform: none !important;
  }
}
</style>
