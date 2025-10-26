<script setup lang="ts">
const stats = [
  { value: "100", label: "Active Users" },
  { value: "1K", label: "Tickets Resolved" },
  { value: "4.5", label: "Star Reviews" },
  { value: "24/7", label: "Support" },
];
</script>

<template>
  <section class="py-24 max-w-[1440px] mx-auto px-4 relative">
    <div class="container-app">
      <div
        className="w-40 h-40 rounded-full bg-[#f2f2f2] absolute -z-10 left-0 top-0"
      />
      <div
        className="w-40 h-40 rounded-full bg-[#f2f2f2] absolute -z-10 right-0 bottom-0"
      />
      <div class="grid grid-cols-2 md:grid-cols-4 gap-8 z-10">
        <div
          v-for="(stat, index) in stats"
          :key="index"
          class="text-center p-6 bg-white rounded-xl shadow-sm border border-border hover:scale-105 transition-transform duration-400"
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
