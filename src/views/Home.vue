<script setup lang="ts">
import Hero from "@/components/homepage/Hero.vue";
import Footer from "@/components/homepage/Footer.vue";
import Stats from "@/components/homepage/Stats.vue";
import { features } from "@/lib/data";
</script>

<template>
  <div>
    <Hero />

    <main
      class="max-w-[1440px] mx-auto p-4 py-12 flex flex-col gap-3 text-center relative"
    >
      <div
        className="w-40 h-40 rounded-full bg-[#f2f2f2] absolute -z-10 left-0 top-10"
      />
      <div
        className="w-40 h-40 rounded-full bg-[#f2f2f2] absolute -z-10 right-0 -bottom-10"
      />
      <h2 class="text-3xl font-semibold font-roboto">
        What <span class="text-neutral-700">We</span> Offer
      </h2>
      <p class="text-lg text-neutral-800 font-medium mb-4">
        Things we offer to make your support pipeline frictionless
      </p>
      <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-6 z-10">
        <div
          v-for="feature in features"
          :key="feature.id"
          class="p-5 border rounded-lg bg-white shadow-lg flex flex-col gap-3 items-center hover:scale-105 transition-transform duration-400"
        >
          <component :is="feature.icon" :size="24" class="text-center" />
          <h3 class="font-medium text-lg font-roboto">
            {{ feature.title }}
          </h3>
          <p>{{ feature.description }}</p>
        </div>
      </div>
    </main>

    <Stats />

    <Footer />
  </div>
</template>
