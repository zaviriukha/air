<template>
  <section class="bg-black mx-auto relative overflow-hidden" data-theme="dark">
    <div
      aria-hidden="true"
      class="absolute pointer-events-none z-0 left-1/2 top-[-32%] w-full h-[1200px] bg-no-repeat bg-[length:100%_100%] [background-image:url('/lines.svg')] [transform:translate(calc(-50%_+_-5px),_-49px)] lg:top-[-28%] lg:h-[1000px] lg:[transform:translate(calc(-50%_+_-8px),_-40px)] md:top-[-24%] md:h-[900px] md:[transform:translate(calc(-50%_+_-12px),_-36px)] sm:top-[-22%] sm:h-[760px] sm:[transform:translate(calc(-50%_+_-16px),_-28px)]"
    ></div>

    <div class="relative z-10 mx-auto w-full max-w-[1444px] h-[735px] overflow-hidden">
      <div
        class="relative pl-[71px] pr-[162px] pt-[128px] pb-[144px] lg:pl-[56px] lg:pr-[120px] lg:pt-[112px] lg:pb-[120px] md:pl-[44px] md:pr-[84px] md:pt-[96px] md:pb-[96px] sm:pl-[28px] sm:pr-[28px] sm:pt-[72px] sm:pb-[80px]"
      >
        <div class="text-white">
          <div
            class="font-semibold leading-none xl:text-[140px] lg:text-[128px] md:text-[110px] sm:text-[88px]"
          >
            AI YouTube
          </div>

          <div class="flex items-center">
            <BtnWhatIsThis />
            <div
              class="font-semibold leading-none mt-[-6px] xl:text-[140px] lg:text-[128px] md:text-[110px] sm:text-[88px]"
            >
              Metadata
            </div>
          </div>
          <div class="flex items-center">
            <h2
              class="xl:text-[140px] lg:text-[128px] md:text-[110px] sm:text-[88px] mt-[-10px] font-semibold leading-none z-0 mr-3"
            >
              Translation
            </h2>

            <div class="z-10">
              <p
                class="lg:text-[17px] md:text-[16px] sm:text-[16px] lg:leading-[1.45] md:leading-[1.55] sm:leading-[1.6] pt-5 font-normal text-white/85"
              >
                Take Your YouTube Content<br />
                Global by Localizing Your<br />
                YouTube Metadata.
              </p>
            </div>
          </div>
        </div>
      </div>

      <BtnTryForFree />
    </div>
  </section>
</template>

<script setup>
import BtnWhatIsThis from '../ui/BtnWhatIsThis.vue'
import BtnTryForFree from '../ui/BtnTryForFree.vue'
</script>
