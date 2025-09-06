<template>
  <div class="[perspective:1000px] will-change-transform mr-[30px]">
    <a
      class="glass-btn inline-flex items-center justify-between w-[271px] h-[87px] rounded-[16px] px-[20px] py-[16px] transform-gpu transition-transform duration-300 ease-[cubic-bezier(.22,.61,.36,1)] hover:[transform:translateY(-1px)_translateZ(16px)_scale(1.035)] focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white/40"
    >
      <span class="text-[#FFE2F9] text-[21px] font-semibold uppercase leading-none">
        What is this ?
      </span>

      <span class="play-ring grid place-items-center w-[55px] h-[55px] rounded-full">
        <span
          class="ml-[2px] block w-0 h-0 border-y-[8px] border-y-transparent border-l-[14px] border-l-[#FFE2F9]"
        ></span>
      </span>
    </a>
  </div>
</template>

<style lang="scss" scoped>
$grad-base: linear-gradient(45deg, #62ffa6 0%, #ff77e9 35%, #ffd1f1 65%, #ff77e9 100%);
$grad-hover: linear-gradient(45deg, #62ffa6 0%, #5bb0ff 35%, #a8c8ff 65%, #2e6bff 100%);

.glass-btn {
  position: relative;
  isolation: isolate;
  backdrop-filter: blur(6px);
  -webkit-backdrop-filter: blur(6px);
  background: rgba(10, 10, 10, 0.35);

  &::before {
    content: '';
    position: absolute;
    inset: 0;
    border-radius: 16px;
    padding: 2px;
    background: $grad-base;
    -webkit-mask:
      linear-gradient(#000 0 0) content-box,
      linear-gradient(#000 0 0);
    -webkit-mask-composite: xor;
    mask-composite: exclude;
    z-index: -1;
  }

  &::after {
    content: '';
    position: absolute;
    inset: 2px;
    border-radius: 14px;
    background: rgba(255, 255, 255, 0.03);
    z-index: -1;
  }

  .play-ring {
    position: relative;
    background: rgba(0, 0, 0, 0.25);
    backdrop-filter: blur(4px);
    -webkit-backdrop-filter: blur(4px);

    &::before {
      content: '';
      position: absolute;
      inset: 0;
      border-radius: 999px;
      padding: 2px;
      background: $grad-base;
      -webkit-mask:
        linear-gradient(#000 0 0) content-box,
        linear-gradient(#000 0 0);
      -webkit-mask-composite: xor;
      mask-composite: exclude;
    }
  }

  &:hover {
    &::before {
      background: $grad-hover;
    }
    .play-ring::before {
      background: $grad-hover;
    }
  }
}

@media (prefers-reduced-motion: reduce) {
  .glass-btn {
    transition: none !important;
  }
}
</style>
<script setup lang="ts"></script>
