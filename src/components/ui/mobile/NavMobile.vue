<template>
  <header class="bg-black">
    <div
        class="mx-auto w-full h-[90px] flex items-center justify-between pl-[24px] pt-[27px] pr-0"
    >
      <div class="flex items-center mr-5">
        <a href="/" class="h-[27px] w-[110px]">
          <img src="/logo_m.svg" alt="Logo" />
        </a>
      </div>

      <!-- уся навігація з горизонтальним скролом -->
      <div
          class="flex items-center overflow-x-auto whitespace-nowrap gap-3 pr-[20px] pb-2 -mb-2 snap-x"
      >
        <nav>
          <ul class="flex items-center gap-1">
            <li v-for="item in MOBILE_NAV" :key="item.href" class="snap-start">
              <a :href="item.href" :class="pillBase">
                {{ item.label }}
              </a>
            </li>
          </ul>
        </nav>

        <div class="flex items-center gap-[22px] pl-[8px] snap-end">
          <a href="#login" class="uppercase text-base font-bold hover:text-[#888888] text-white">
            Login
          </a>
          <BtnSignUp />
        </div>
      </div>
    </div>
  </header>
</template>

<script setup>
import BtnSignUp from '../BtnSignUp.vue'

const MOBILE_NAV = Object.freeze([
  { href: '#about',   label: 'About' },
  { href: '#how',     label: 'How it works' },
  { href: '#cases',   label: 'Cases' },
  { href: '#pricing', label: 'Pricing' },
  { href: '#faq',     label: 'FAQ' },
])

const pillBase =
    'whitespace-nowrap uppercase text-xs hover:text-[#D3D3D3] ' +
    'text-[#999999] border border-[#999999] px-[12px] py-[10px] rounded-[20px]'
</script>
