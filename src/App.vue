<script setup>
import AppNav from './components/AppNav.vue'
import HeroSection from './components/sections/HeroSection.vue'
import AnnouncementSection from './components/sections/AnnouncementSection.vue'
import DoubtsSection from './components/sections/DoubtsSection.vue'
import SliderSection from "./components/sections/SliderSection.vue";
</script>

<template>
  <div class="min-h-dvh">
    <AppNav />
    <main class="mx-auto w-full">
      <HeroSection />
      <AnnouncementSection />
      <DoubtsSection />
      <SliderSection/>
    </main>
  </div>
</template>

<style scoped></style>
