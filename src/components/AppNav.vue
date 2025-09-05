<template>
  <header class="bg-black">
    <div
      class="mx-auto w-full max-w-[1444px] h-[90px] flex items-center justify-between pl-[82px] pt-[18px] pb-[17px] pr-[57px] border-[#4E4E4E] border"
    >
      <div class="flex items-center gap-3">
        <a href="/" class="h-[42px] w-[312px]">
          <img src="/logo.svg" alt="Logo" />
        </a>
      </div>

      <div class="flex items-center">
        <nav class="hidden xl:block pr-[96px]">
          <ul class="flex items-center gap-[26px]">
            <li>
              <a class="uppercase text-xs hover:text-[#D3D3D3] text-white" href="#about">About</a>
            </li>
            <li>
              <a class="uppercase text-xs hover:text-[#D3D3D3] text-white" href="#how"
                >How it works</a
              >
            </li>
            <li>
              <a class="uppercase text-xs hover:text-[#D3D3D3] text-white" href="#cases">Cases</a>
            </li>
            <li>
              <a class="uppercase text-xs hover:text-[#D3D3D3] text-white" href="#pricing"
                >Pricing</a
              >
            </li>
            <li>
              <a class="uppercase text-xs hover:text-[#D3D3D3] text-white" href="#faq">FAQ</a>
            </li>
          </ul>
        </nav>

        <div class="flex items-center gap-[22px]">
          <a href="#login" class="uppercase text-base font-bold hover:text-[#888888] text-white"
            >Login</a
          >
          <BtnSignUp />
        </div>
      </div>
    </div>
  </header>
</template>

<script setup>
import BtnSignUp from './ui/BtnSignUp.vue'
</script>

<style scoped></style>
