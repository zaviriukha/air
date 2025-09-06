<script setup lang="js">
import { ref, onMounted, nextTick } from 'vue'
import BtnAnswer from './BtnAnswer.vue'

const show = ref(false)
const panel = ref(null)
const panelHeight = ref(0)

const props = defineProps({
  label: { type: String, required: true },
  img: { type: String, required: true },
  desc: { type: String, default: '' },
  cta: { type: String, default: 'START FOR FREE' },
})

const emit = defineEmits(['expand'])

onMounted(async () => {
  await nextTick()
  panelHeight.value = panel.value?.scrollHeight || 0
})

function onEnter() {
  show.value = true
  emit('expand', panelHeight.value + 24)
}
function onLeave() {
  show.value = false
  emit('expand', 0)
}
</script>

<template>
  <div @mouseenter="onEnter" @mouseleave="onLeave" class="relative inline-block">
    <div
      class="relative w-[322px] h-[321px] bg-no-repeat bg-center"
      :style="{ backgroundImage: `url(${props.img})`, backgroundSize: '322px 321px' }"
    >
      <span
        class="absolute inset-0 flex items-center justify-center text-white text-[34px] font-semibold leading-none lg:z-[11]"
      >
        {{ props.label }}
      </span>

      <div
        ref="panel"
        class="absolute left-1/2 -translate-x-1/2 lg:top-1/2 top-[185px] z-[10] w-[321px] px-[33px] lg:pb-[86px] pb-[40px] pt-[45px] bg-black text-white shadow-lg transform-gpu transition-all duration-300 ease-out"
        :class="show ? 'opacity-100 translate-y-0' : 'opacity-0 -translate-y-1 pointer-events-none'"
        aria-hidden="!show"
      >
        <p class="text-center leading-relaxed font-normal text-[19px] text-[#D9D9D9]">
          {{ props.desc }}
        </p>
        <div class="flex justify-center mt-6">
          <BtnAnswer :label="props.cta" />
        </div>
      </div>
    </div>
  </div>
</template>
