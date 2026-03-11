<script setup lang="ts">
import ThreeBackground from './components/ThreeBackground.vue'
import Navbar from './components/Navbar.vue'
</script>

<template>
  <ClientOnly>
    <ThreeBackground />
  </ClientOnly>
  <Navbar />
  <RouterView />
</template>
