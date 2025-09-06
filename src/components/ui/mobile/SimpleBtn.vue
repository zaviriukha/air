<template>
  <a
      :href="href"
      :class="[
      'inline-flex items-center justify-center select-none whitespace-nowrap',
      'font-semibold uppercase leading-none transition-colors',
      widthClass, heightClass, radiusClass,
      'border',
      variant === 'outline' ? 'bg-transparent' : '',
      extraClass
    ]"
      :style="styleObj"
  >
    <span
        v-if="showArrow"
        class="mr-2 block w-0 h-0 border-y-[8px] border-y-transparent border-l-[14px]"
        :style="{ borderLeftColor: text }"
    />
    <span :class="['leading-none', fontSizeClass]">
      {{ label }}
    </span>
  </a>
</template>

<script setup lang="js">
import { computed } from 'vue'

const props = defineProps({
  variant: { type: String, default: 'outline' },
  label: { type: String, default: 'Button' },
  href: { type: String, default: '#' },

  text:   { type: String, default: '#FFFFFF' },
  border: { type: String, default: '' },
  bg:     { type: String, default: '#0B42FF' },

  widthClass:  { type: String, default: 'w-[276px]' },
  heightClass: { type: String, default: 'h-[70px]' },
  radiusClass: { type: String, default: 'rounded-[16px]' },
  fontSizeClass: { type: String, default: 'text-[14px]' },

  showArrow: { type: Boolean, default: true },

  extraClass: { type: String, default: '' },
})

const { variant, text, border, bg } = props

const styleObj = computed(() => {
  const base = {
    color: text,
    borderColor: border || text
  }
  if (variant === 'filled') {
    base.backgroundColor = bg
  } else {
    base.backgroundColor = 'transparent'
  }
  return base
})
</script>
