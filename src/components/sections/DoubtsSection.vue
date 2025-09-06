<script setup lang="js">
import { ref, onMounted, onBeforeUnmount } from 'vue'
import SimpleBtn from "../ui/mobile/SimpleBtn.vue";

const area = ref(null)
const badge = ref(null)

let rect = null
let w = 160,
  h = 48
let x = 0,
  y = 0,
  tx = 0,
  ty = 0
let s = 0,
  ts = 0
let rafId = null

const PADDING = 8
const LERP = 0.22

const canHover =
  window.matchMedia?.('(hover: hover)').matches && window.matchMedia?.('(pointer: fine)').matches
const reduce = window.matchMedia?.('(prefers-reduced-motion: reduce)').matches

function clamp(v, min, max) {
  return Math.max(min, Math.min(max, v))
}

function measure() {
  rect = area.value.getBoundingClientRect()
  const r = badge.value.getBoundingClientRect()
  if (r.width && r.height) {
    w = r.width
    h = r.height
  }
}

function tick() {
  x += (tx - x) * LERP
  y += (ty - y) * LERP
  s += (ts - s) * 0.25

  const el = badge.value
  el.style.left = x + 'px'
  el.style.top = y + 'px'
  el.style.transform = `translate(-50%,-50%) scale(${s})`
  el.style.opacity = s.toFixed(3)
  el.style.visibility = s > 0.02 ? 'visible' : 'hidden'

  if (s < 0.02 && ts === 0) {
    rafId = null
    return
  }
  rafId = requestAnimationFrame(tick)
}

function placeTo(e) {
  const cx = clamp(e.clientX - rect.left, PADDING + w / 2, rect.width - PADDING - w / 2)
  const cy = clamp(e.clientY - rect.top, PADDING + h / 2, rect.height - PADDING - h / 2)
  tx = cx
  ty = cy
}

function onEnter(e) {
  if (!canHover || reduce) return
  measure()
  placeTo(e)
  x = tx
  y = ty
  ts = 1
  if (!rafId) rafId = requestAnimationFrame(tick)
}

function onMove(e) {
  if (!rect || !canHover || reduce) return
  placeTo(e)
}

function onLeave() {
  if (!canHover || reduce) return
  ts = 0
}

function onResizeOrScroll() {
  if (!area.value) return
  measure()
}

onMounted(() => {
  const el = badge.value
  el.style.left = '0px'
  el.style.top = '0px'
  el.style.transform = 'translate(-50%,-50%) scale(0)'
  el.style.opacity = '0'
  el.style.visibility = 'hidden'
  window.addEventListener('resize', onResizeOrScroll, { passive: true })
  window.addEventListener('scroll', onResizeOrScroll, { passive: true })
})

onBeforeUnmount(() => {
  if (rafId) cancelAnimationFrame(rafId)
  window.removeEventListener('resize', onResizeOrScroll)
  window.removeEventListener('scroll', onResizeOrScroll)
})
</script>

<template>
  <section class="bg-black mx-auto relative overflow-hidden" data-theme="dark">
    <div
      ref="area"
      class="flex flex-col items-center relative z-10 mx-auto w-full max-w-[1444px] xl:h-[885px]  overflow-hidden xl:px-[258px] lg:px-[80px] px-[50px] lg:pt-[135px] pt-[60px] xl:pb-[293px] pb-[193px]"
      @pointerenter="onEnter"
      @pointermove="onMove"
      @pointerleave="onLeave"
    >
      <h2 class="text-white lg:text-[111px] text-[54px] leading-none text-center">
        Still Not Sure What Results Can You Expect?
      </h2>
      <h3
        class="text-white/80 lg:text-[22px] text-[14px] leading-none text-center font-medium pt-[35px] md:px-[169px] px-4 lg:mb-0 mb-[36px]"
      >
        Find out how many views AI Metadata Translation can bring to your channel, and how much time
        it saves!
      </h3>
      <SimpleBtn
          variant="filled"
          label="read more"
          href="#try"
          bg="#0B42FF"
          border="#0B42FF"
          text="#FFFFFF"
          :show-arrow="false"
          height-class="h-[65px]"
          class="lg:hidden block"
      />

      <div
        ref="badge"
        class="pointer-events-none absolute z-[1000] w-[175px] h-[175px] inline-flex items-center justify-center px-5 h-12 rounded-full bg-[#0B42FF] font-semibold whitespace-nowrap text-white font-bold uppercase tracking-[0.12em] text-[16px] shadow-lg"
      >
        Get Forecast
      </div>
    </div>
  </section>
</template>
