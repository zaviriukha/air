<script setup>
import HeroSection from './components/sections/HeroSection.vue'
import AnnouncementSection from './components/sections/AnnouncementSection.vue'
import DoubtsSection from './components/sections/DoubtsSection.vue'
import SliderSection from './components/sections/SliderSection.vue'
import NavSection from './components/sections/NavSection.vue'
</script>

<template>
  <div class="min-h-dvh">
    <NavSection />
    <main class="mx-auto w-full pt-[90px] bg-black">
      <HeroSection />
      <AnnouncementSection />
      <DoubtsSection />
      <SliderSection />
    </main>
  </div>
</template>

<style scoped></style>
