<template>
  <header
    :class="[
      'fixed inset-x-0 top-0 z-50 transition-colors duration-300',
      theme === 'dark'
        ? 'bg-black text-white border-b border-[#4E4E4E]'
        : 'bg-white text-black border-b border-[#E5E5E5]',
    ]"
    role="banner"
  >
    <div
      class="mx-auto w-full h-[90px] flex items-center justify-between xl:pl-[180px] lg:px-[50px] pt-[18px] pb-[17px] xl:pr-[57px]"
    >
      <div class="flex items-center gap-3">
        <a href="/" class="h-[42px] w-[312px] block">
          <img v-if="theme === 'dark'" src="/logo.svg" alt="Logo" />
          <img v-else src="/logo-dark.svg" alt="Logo" />
        </a>
      </div>

      <div class="flex items-center">
        <nav class="hidden lg:block xl:pr-[96px] lg:pr-[25px]">
          <ul class="flex items-center xl:gap-[26px] gap-[16px]">
            <li v-for="item in items" :key="item.href">
              <a
                :href="item.href"
                class="uppercase text-xs transition-colors"
                :class="
                  theme === 'dark'
                    ? 'text-white hover:text-[#D3D3D3]'
                    : 'text-black hover:text-[#6B6B6B]'
                "
              >
                {{ item.label }}
              </a>
            </li>
          </ul>
        </nav>

        <div class="flex items-center gap-[22px]">
          <a
            href="#login"
            class="uppercase text-base font-bold transition-colors"
            :class="
              theme === 'dark'
                ? 'text-white hover:text-[#888888]'
                : 'text-black hover:text-[#6B6B6B]'
            "
          >
            Login
          </a>
          <BtnSignUp :dark="theme === 'dark'" />
        </div>
      </div>
    </div>
  </header>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'
import BtnSignUp from '../ui/BtnSignUp.vue'

const items = [
  { href: '#about', label: 'About' },
  { href: '#how', label: 'How it works' },
  { href: '#cases', label: 'Cases' },
  { href: '#pricing', label: 'Pricing' },
  { href: '#faq', label: 'FAQ' },
]

const theme = ref('dark')

const HEADER_H = 90
let ticking = false

function updateTheme() {
  const sections = document.querySelectorAll('[data-theme]')
  const y = HEADER_H + 1

  for (const el of sections) {
    const r = el.getBoundingClientRect()
    if (r.top <= y && r.bottom > y) {
      const t = (el.getAttribute('data-theme') || 'light').toLowerCase()
      theme.value = t === 'dark' ? 'dark' : 'light'
      break
    }
  }
}

function onScroll() {
  if (!ticking) {
    window.requestAnimationFrame(() => {
      updateTheme()
      ticking = false
    })
    ticking = true
  }
}

function onResize() {
  updateTheme()
}

onMounted(() => {
  updateTheme()
  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('resize', onResize)
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('resize', onResize)
})
</script>
