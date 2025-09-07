<script setup lang="js">
import { ref, computed, onMounted, onBeforeUnmount, nextTick, watch } from 'vue'
import AnswerCard from '../ui/AnswerCard.vue'

const BASE_DESKTOP = 1185 // як у тебе
const extra = ref(0) // px, що прилітає з AnswerCard (@expand)
function onExpand(px) {
  extra.value = px
}

// брейкпоінт: з 1024px — десктоп
const isLg = useMedia('(min-width: 1024px)')

// refs для вимірювання базової висоти на мобайлі
const wrapRef = ref(null) // внутрішній контент, який вимірюємо
const baseMobile = ref(0) // базова висота контенту без popup
let ro

// вимір бази (мобайл/планшет)
async function measureBase() {
  await nextTick()
  if (!wrapRef.value) return
  // беремо реальну висоту контенту (без будь-яких штучних height)
  baseMobile.value = Math.ceil(wrapRef.value.scrollHeight)
}

function initRO() {
  if (typeof ResizeObserver === 'undefined' || !wrapRef.value) return
  ro = new ResizeObserver(() => {
    if (!isLg.value) measureBase() // на мобайлі відслідковуємо зміни контенту
  })
  ro.observe(wrapRef.value)
}

onMounted(async () => {
  await measureBase()
  initRO()
  window.addEventListener('resize', onResize, { passive: true })
})
onBeforeUnmount(() => {
  ro?.disconnect?.()
  window.removeEventListener('resize', onResize)
})
function onResize() {
  // дебаунс через rAF
  cancelAnimationFrame(onResize._raf || 0)
  onResize._raf = requestAnimationFrame(measureBase)
}

// утиліта брейкпоінта
function useMedia(query) {
  const matches = ref(false)
  let mql, handler
  onMounted(() => {
    mql = window.matchMedia(query)
    handler = (e) => (matches.value = e.matches)
    matches.value = mql.matches
    mql.addEventListener('change', handler)
  })
  onBeforeUnmount(() => mql?.removeEventListener('change', handler))
  return matches
}

// при зміні брейкпоінта — переміряти базу
watch(isLg, async () => {
  if (!isLg.value) await measureBase()
})

// обчислюємо стилі контейнера
const containerStyle = computed(() => {
  const base = isLg.value ? BASE_DESKTOP : baseMobile.value || 0
  const h = Math.max(0, base + (extra.value || 0))
  return {
    height: h ? `${h}px` : 'auto',
    minHeight: h ? `${h}px` : '0px',
    transition: 'height .3s ease, min-height .3s ease',
  }
})

const desc =
  "Awesome! Localizing your YouTube metadata is a perfect choice for you. Let's translate your video titles, descriptions, and tags, so people from all around the globe can discover your content."
</script>

<template>
  <section class="bg-white mx-auto relative" data-theme="light">
    <div
      class="w-full h-[140px] [background-image:url('/tetris.svg')] bg-repeat-x [background-position:0_100%] bg-[length:1440px_140px]"
    />
    <!-- КОНТЕЙНЕР з динамічною висотою і плавним переходом -->
    <div
      class="pt-[70px]"
      :class="isLg ? 'overflow-hidden' : 'overflow-visible'"
      :style="containerStyle"
    >
      <!-- ВСЕРЕДИНІ — обгортка, яку ми вимірюємо на мобайлі -->
      <div ref="wrapRef">
        <div
          class="xl:px-[360px] lg:px-[75px] flex flex-col items-center justify-between pb-[76px] px-[40px]"
        >
          <img
            src="/Bullhorn.svg"
            alt="Bullhorn"
            class="lg:mb-[28px] mb-[42px] lg:h-[199px] md:h-[130px] h-[83px] lg:w-[199px] md:w-[130px] w-[83px]"
          />
          <h2
            class="lg:text-[74px] text-[38px] font-semibold text-center text-black leading-none pb-[65px]"
          >
            Are your videos understandable without voice narration?
          </h2>
          <h2
            class="relative md:text-[38px] text-[16px] font-semibold text-center after:content-[''] after:block after:mx-auto after:w-[30px] after:h-[48px] after:mt-8 after:[background-image:url('/arrow.svg')] after:bg-no-repeat after:bg-contain leading-none"
          >
            Choose answer
          </h2>
        </div>

        <div class="xl:px-[150px] lg:px-[40px] xl:pb-[180px] lg:pb-[140px]">
          <!-- 1 колонка до lg, 3 колонки на ≥lg -->
          <div class="grid grid-cols-1 lg:grid-cols-3 gap-14 place-items-center">
            <AnswerCard
              label="Partially"
              img="/un1.svg"
              :desc="desc"
              cta="test"
              @expand="onExpand"
            />
            <AnswerCard
              label="Yes"
              img="/un2.svg"
              :desc="desc"
              cta="START FOR FREE"
              @expand="onExpand"
            />
            <AnswerCard
              label="No"
              img="/un3.svg"
              :desc="desc"
              cta="START FOR FREE"
              @expand="onExpand"
            />
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
