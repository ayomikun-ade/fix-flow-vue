<script setup lang="ts">
import { Toaster } from "@/components/ui/sonner";
import Navbar from "@/components/homepage/Navbar.vue";
import "vue-sonner/style.css";
</script>

<template>
  <div id="app">
    <Navbar />
    <RouterView />
    <Toaster />
  </div>
</template>

<style scoped></style>
