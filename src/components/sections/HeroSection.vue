<template>
  <section class="bg-black mx-auto relative overflow-hidden" data-theme="dark">
    <div
        aria-hidden="true"
        class="absolute pointer-events-none z-0 left-1/2 top-[-32%] w-full h-[1200px]
         bg-no-repeat bg-[length:100%_100%]
         [background-image:url('/lines.svg')]
         max-[426px]:[background-image:url('/lines_m.svg')]
         [transform:translate(calc(-50%_+_-5px),_-49px)]
         lg:top-[-28%] lg:h-[1000px] lg:[transform:translate(calc(-50%_+_-8px),_-40px)]
         md:top-[-24%] md:h-[900px] md:[transform:translate(calc(-50%_+_-12px),_-36px)]
         sm:top-[-25%] sm:h-[760px] sm:[transform:translate(calc(-50%_+_-16px),_-28px)]
         max-[425px]:h-[900px] max-[425px]:top-[-18%]"
    ></div>

    <div class="relative z-10 mx-auto w-full max-w-[1444px] h-[735px] overflow-hidden">
      <div
        class="relative  lg:pl-[56px] lg:pr-[120px] lg:pt-[112px] lg:pb-[120px] md:pl-[44px] md:pr-[84px] md:pt-[96px] md:pb-[96px] px-0 pt-[155px]"
      >
        <div class="text-white lg:text-left lg:items-start items-center text-center flex flex-col">
          <div
            class="font-semibold lg:leading-none leading-18 xl:text-[140px] lg:text-[128px] text-[65px] "
          >
            AI YouTube
          </div>

          <div class="flex items-center">
            <BtnWhatIsThis class="hidden lg:block" />
            <div
              class="font-semibold lg:leading-none leading-18 mt-[-6px] xl:text-[140px] lg:text-[128px] text-[65px] "
            >
              Metadata
            </div>
          </div>
          <div class="flex items-center lg:flex-row flex-col">
            <h2
              class="xl:text-[140px] lg:text-[128px] text-[65px] mt-[-10px] font-semibold lg:leading-none leading-18 z-0 lg:mr-3"
            >
              Translation
            </h2>

              <p
                class="lg:text-[17px] lg:w-[236px] w-[300px] mb-[40px] lg:mb-0 text-[16px] lg:leading-[1.45] md:leading-[1.55] sm:leading-[1.6] pt-5 font-normal text-white/85"
              >
                Take Your YouTube Content
                Global by Localizing Your
                YouTube Metadata.
              </p>
          </div>
          <div class="lg:hidden block flex flex-col">
            <SimpleBtn
                variant="filled"
                label="TRY FOR FREE"
                href="#try"
                bg="#0B42FF"
                border="#0B42FF"
                text="#FFFFFF"
                :show-arrow="false"
                height-class="h-[65px]"
                class="mb-5"
            />

            <SimpleBtn
                variant="outline"
                label="What is this ?"
                href="#what"
                text="#FFFFFF"
                :show-arrow="true"
                height-class="h-[70px]"
            />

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
import SimpleBtn from "../ui/mobile/SimpleBtn.vue";
</script>
