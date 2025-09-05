<template>
  <div
    ref="area"
    class="relative overflow-hidden"
    @pointerenter="onEnter"
    @pointermove="onMove"
    @pointerleave="onLeave"
  >
    <slot />

    <div
      ref="badge"
      class="pointer-events-none absolute z-[1000] rounded-full w-12 h-12 bg-[#0B42FF] shadow-lg"
      style="transform: translate(0, 0) scale(0.6); opacity: 0; visibility: hidden"
    />
  </div>
</template>

<script setup lang="js">
import { ref } from 'vue'
import { gsap } from 'gsap'

const area = ref(null)
const badge = ref(null)

let rect, xTo, yTo, scaleTo, alphaTo
let badgeW = 48,
  badgeH = 48 // w-12/h-12 => 48px

const noHover = !window.matchMedia?.('(hover: hover)').matches
const reduce = window.matchMedia?.('(prefers-reduced-motion: reduce)').matches

function clamp(n, min, max) {
  return Math.max(min, Math.min(max, n))
}

function measure() {
  rect = area.value.getBoundingClientRect()
}

function onEnter(e) {
  if (noHover || reduce) return

  if (!xTo) {
    xTo = gsap.quickTo(badge.value, 'x', { duration: 0.2, ease: 'power2' })
    yTo = gsap.quickTo(badge.value, 'y', { duration: 0.2, ease: 'power2' })
    scaleTo = gsap.quickTo(badge.value, 'scale', { duration: 0.18, ease: 'power2.out' })
    alphaTo = gsap.quickTo(badge.value, 'autoAlpha', { duration: 0.12, ease: 'power2.out' })
  }

  measure()
  // стартова позиція (центр кола під курсором, але в межах контейнера)
  const x = clamp(e.clientX - rect.left, badgeW / 2, rect.width - badgeW / 2)
  const y = clamp(e.clientY - rect.top, badgeH / 2, rect.height - badgeH / 2)

  gsap.set(badge.value, { x: x - badgeW / 2, y: y - badgeH / 2, visibility: 'visible' })
  scaleTo(1)
  alphaTo(1)
}

function onMove(e) {
  if (noHover || reduce || !rect) return
  const x = clamp(e.clientX - rect.left, badgeW / 2, rect.width - badgeW / 2)
  const y = clamp(e.clientY - rect.top, badgeH / 2, rect.height - badgeH / 2)
  xTo(x - badgeW / 2)
  yTo(y - badgeH / 2)
}

function onLeave() {
  if (reduce) return
  gsap.to(badge.value, {
    scale: 0.6,
    autoAlpha: 0,
    duration: 0.18,
    ease: 'power2.out',
    onComplete: () => gsap.set(badge.value, { visibility: 'hidden' }),
  })
}
</script>
