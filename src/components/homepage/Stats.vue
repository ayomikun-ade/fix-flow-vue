<script setup lang="ts">
const stats = [
  { value: "10K+", label: "Active Users" },
  { value: "50K+", label: "Tickets Resolved" },
  { value: "99.9%", label: "Uptime" },
  { value: "24/7", label: "Support" },
];
</script>

<template>
  <section class="py-24 max-w-[1440px] mx-auto px-4">
    <div class="container-app">
      <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
        <div
          v-for="(stat, index) in stats"
          :key="index"
          class="text-center p-6 rounded-xl shadow-sm border border-border"
        >
          <div class="text-4xl md:text-5xl font-bold mb-2">
            {{ stat.value }}
          </div>
          <div class="text-sm md:text-base text-muted-foreground">
            {{ stat.label }}
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
