<script setup lang="ts">
import type { Component } from "vue";

interface StatCardProps {
  title: string;
  value: number;
  icon: Component;
  description?: string;
}

defineProps<StatCardProps>();
</script>

<template>
  <div
    class="bg-card border border-border rounded-xl p-6 shadow-sm hover:shadow-medium transition-all"
  >
    <div class="flex items-start justify-between mb-4">
      <div>
        <p class="text-sm font-medium text-muted-foreground mb-1">
          {{ title }}
        </p>
        <h3 class="text-3xl font-bold">{{ value }}</h3>
        <p v-if="description" class="text-xs text-muted-foreground mt-2">
          {{ description }}
        </p>
      </div>
      <div
        class="w-8 h-8 rounded-lg bg-[#1d1d1d] flex items-center justify-center"
      >
        <component :is="icon" class="h-4 w-4 text-primary-foreground" />
      </div>
    </div>
  </div>
</template>

<style scoped></style>
