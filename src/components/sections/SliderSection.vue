<template>
  <section class="bg-white py-[120px] md:pt-[80px] mt:pb-[120px]" data-theme="light">
    <div class="lg:hidden px-5">
      <Swiper
          :modules="[Keyboard, A11y]"
          direction="horizontal"
          :slides-per-view="'auto'"
          :space-between="16"
          :slides-offset-before="16"
          :slides-offset-after="16"
          :speed="500"
          :centered-slides="false"
          keyboard
          class="w-full overflow-visible"
          :initial-slide="0"
          @slideChange="onMobileChange"
      >
        <SwiperSlide
            v-for="s in slides"
            :key="`m-${s.id}`"
            class="!w-[317px] !flex-shrink-0"
        >
          <article
              class="rounded-[20px] border-2 border-black px-[30px] pt-[60px] pb-[68px] bg-white w-full h-[397px]"
          >
            <div class="mb-6">
              <div class="h-[53px] w-[53px] grid place-items-center rounded-full border-2 border-black text-[16px] font-bold">
                {{ s.id }}
              </div>
            </div>
            <h3 class="text-[22px] font-semibold leading-tight mb-4">{{ s.title }}</h3>
            <p class="text-[16px] leading-[1.6] text-black">{{ s.text }}</p>
          </article>
        </SwiperSlide>
      </Swiper>

      <div class="mt-6 flex justify-center">
        <div class="w-[188px] h-[8px] rounded-full bg-neutral-200 relative overflow-hidden">
          <div class="absolute inset-y-0 left-0 bg-[#2D5BFF] transition-all duration-300" :style="{ width: mobileFill }" />
        </div>
      </div>
    </div>

    <div class="relative mx-auto max-w-[1137px] pl-[65px] h-auto lg:h-[600px] hidden lg:block">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-8 items-center">
        <div class="relative">
          <div
            class="hidden lg:block absolute left-[-34px] top-0 h-full w-[6px] rounded-full bg-neutral-200/80 overflow-hidden"
          >
            <div
              class="w-full bg-[#2D5BFF] transition-all duration-500"
              :style="{ height: fillPct }"
            />
          </div>

          <Swiper
            :modules="[Mousewheel, Keyboard, A11y, Controller]"
            direction="vertical"
            :slides-per-view="'auto'"
            :space-between="28"
            :speed="700"
            :mousewheel="{ forceToAxis: true, sensitivity: 1 }"
            keyboard
            class="h-[640px] overflow-visible"
            :initial-slide="0"
            :centered-slides="false"
            :watch-slides-progress="true"
            :resistance-ratio="0.85"
            @swiper="onLeftInit"
            @slideChange="onSlideChange"
          >
            <SwiperSlide v-for="(s, i) in slides" :key="s.id" class="!h-auto">
              <div
                class="min-h-[360px] sm:min-h-[380px] lg:min-h-[420px] pr-6 transition-opacity duration-400"
                :class="i === active ? 'opacity-100' : 'opacity-60'"
              >
                <div class="mb-[34px] flex items-center gap-4">
                  <div
                    class="h-[53px] w-[53px] grid place-items-center rounded-full border border-black text-[16px] font-medium"
                  >
                    {{ s.id }}
                  </div>
                </div>

                <h2 class="text-[56px] leading-[1.1] mb-[34px] font-semibold">
                  {{ s.title }}
                </h2>

                <p class="max-w-[520px] text-neutral-600 text-[18px]">
                  {{ s.text }}
                </p>
              </div>
            </SwiperSlide>
          </Swiper>
        </div>

        <div class="relative">
          <div class="mx-auto w-[466px] h-[593px] oval-mask overflow-hidden">
            <Swiper
              :modules="[Mousewheel, Keyboard, A11y, Controller]"
              direction="vertical"
              :slides-per-view="1"
              :speed="700"
              :mousewheel="{ forceToAxis: true, sensitivity: 1 }"
              keyboard
              class="h-full"
              :initial-slide="0"
              @swiper="onRightInit"
            >
              <SwiperSlide v-for="s in slides" :key="`v-${s.id}`">
                <div class="w-full h-full grid place-items-center">
                  <img
                    :src="s.visual.src"
                    :alt="s.visual.alt"
                    class="max-w-[90%] max-h-[90%] object-contain"
                    draggable="false"
                  />
                </div>
              </SwiperSlide>
            </Swiper>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="js">
import { ref, computed } from 'vue'
import { Swiper, SwiperSlide } from 'swiper/vue'
import { Mousewheel, Keyboard, A11y, Controller } from 'swiper/modules'
import 'swiper/css'

const slides = [
  {
    id: 1,
    title: 'Connect Your Channel',
    text: "Link your channel to AIR Media-Tech with just a few clicks. It's an ultimate space for creators with over 30 tailored services, including AI Metadata translation.",
    visual: { src: '/sl.svg', alt: 'Connect' },
  },
  {
    id: 2,
    title: 'Get Translations',
    text: 'AI Metadata Translation analyzes your channel, generates translations in minutes, and adds them to your channel automatically.',
    visual: { src: '/sl2.svg', alt: 'Translations' },
  },
  {
    id: 3,
    title: 'Monitor Growth',
    text: "Watch your channel's global views grow! After adding metadata in new languages, you'll see your content reaching new countries along with boosting your income.",
    visual: { src: '/sl3.svg', alt: 'Growth' },
  },
]

const leftSwiper = ref(null)
const rightSwiper = ref(null)
const active = ref(0)
const total = slides.length

function onLeftInit(swiper) {
  leftSwiper.value = swiper
  linkControllers()
}
function onRightInit(swiper) {
  rightSwiper.value = swiper
  linkControllers()
}
function linkControllers() {
  if (leftSwiper.value && rightSwiper.value) {
    leftSwiper.value.controller.control = rightSwiper.value
    rightSwiper.value.controller.control = leftSwiper.value
  }
}
function onSlideChange(swiper) {
  active.value = swiper.activeIndex
}

const fillPct = computed(() => `${((active.value + 1) / total) * 100}%`)

const mobileActive = ref(0)
function onMobileChange(swiper) {
  mobileActive.value = swiper.activeIndex
}
const mobileFill = computed(() => `${((mobileActive.value + 1) / total) * 100}%`)
</script>

<style scoped>
.oval-mask {
  border-radius: 44% / 38%;
}
:deep(.swiper) {
  overscroll-behavior: contain;
}
</style>
