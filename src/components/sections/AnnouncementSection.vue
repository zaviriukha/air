<script setup lang="js">
import { ref } from 'vue'
import AnswerCard from '../ui/AnswerCard.vue'

const BASE = 1185
const extra = ref(0)

function onExpand(px) {
  extra.value = px
}
</script>

<template>
  <section class="bg-white mx-auto relative overflow-hidden" data-theme="light">
    <div
      class="w-full h-[140px] [background-image:url('/tetris.svg')] bg-repeat-x [background-position:0_100%] bg-[length:1440px_140px]"
    ></div>

    <div
      class="pt-[70px] overflow-hidden"
      :style="{
        height: BASE + extra + 'px',
        minHeight: BASE + extra + 'px',
        transition: 'height .3s ease, min-height .3s ease',
      }"
    >
      <div class="px-[360px] flex flex-col items-center justify-between pb-[76px]">
        <img src="/Bullhorn.svg" alt="Bullhorn" class="h-[199px] w-[199px]" />
        <h2 class="text-[74px] font-semibold text-center text-black leading-none pb-[65px]">
          Are your videos understandable without voice narration?
        </h2>
        <h2
          class="relative text-[38px] font-semibold text-center after:content-[''] after:block after:mx-auto after:w-[30px] after:h-[48px] after:mt-8 after:[background-image:url('/arrow.svg')] after:bg-no-repeat after:bg-contain leading-none"
        >
          Choose answer
        </h2>
      </div>

      <div class="px-[150px] pb-[180px]">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-14 place-items-center">
          <AnswerCard
            label="Partially"
            img="/un1.svg"
            desc="Awesome! Localizing your YouTube metadata is a perfect choice for you. Let's translate your video titles, descriptions, and tags, so people from all around the globe can discover your content."
            cta="test"
            @expand="onExpand"
          />
          <AnswerCard
            label="Yes"
            img="/un2.svg"
            desc="Awesome! Localizing your YouTube metadata is a perfect choice for you. Let's translate your video titles, descriptions, and tags, so people from all around the globe can discover your content."
            cta="START FOR FREE"
            @expand="onExpand"
          />
          <AnswerCard
            label="No"
            img="/un3.svg"
            desc="Awesome! Localizing your YouTube metadata is a perfect choice for you. Let's translate your video titles, descriptions, and tags, so people from all around the globe can discover your content."
            cta="START FOR FREE"
            @expand="onExpand"
          />
        </div>
      </div>
    </div>
  </section>
</template>
