<script setup lang="ts">
import { Toaster } from "@/components/ui/sonner";
import Navbar from "@/components/homepage/Navbar.vue";
</script>

<template>
  <div id="app">
    <Navbar />
    <RouterView />
    <Toaster />
  </div>
</template>

<style scoped></style>
