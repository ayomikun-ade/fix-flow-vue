<script setup lang="ts">
import { Button } from "@/components/ui/button";
import { ArrowRight } from "lucide-vue-next";
import WavyTop from "@/assets/wave-top.svg";
import Wavy from "@/assets/wave.svg";
import Circle from "@/assets/circle.svg";
</script>

<template>
  <section
    class="max-w-[1440px] mx-auto p-4 min-h-[calc(100vh-68px)] flex flex-col justify-center items-center text-center gap-6"
  >
    <figure class="absolute top-16 md:top-0 left-0 right-0 z-0">
      <img
        :src="WavyTop"
        alt="Wavy background"
        class="md:h-full w-full object-cover"
        aria-hidden="true"
      />
    </figure>

    <figure class="absolute bottom-0 left-0 right-0 z-0">
      <img
        :src="Wavy"
        alt="Wavy background"
        class="h-36 w-auto md:h-full md:w-full object-cover"
        aria-hidden="true"
      />
    </figure>
    <figure className="absolute inset-0 -z-10">
      <img
        :src="Circle"
        alt="Wavy background"
        className="h-full w-full object-cover"
        aria-hidden="true"
      />
    </figure>
    <div class="max-w-[700px] z-10">
      <div
        class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-primary/10 text-primary mb-6 shadow-sm"
      >
        <span class="text-sm font-medium">Streamline Your Workflow</span>
      </div>
      <h1 class="font-roboto text-5xl font-bold">
        FixFlow - From
        <span class="text-neutral-700">‘Reported’</span> to
        <span class="text-neutral-700">‘Resolved’</span> in Record Time.
      </h1>
      <p class="mt-4 text-lg text-neutral-800 font-medium">
        Track, organize, and resolve support tickets seamlessly. Built for teams
        that value clarity and productivity.
      </p>
      <router-link to="/auth/signup">
        <Button class="mt-6 mr-4"> Get Started <ArrowRight /> </Button>
      </router-link>
      <Button class="mt-6" variant="outline" as-child>
        <router-link to="/auth/login">Log In</router-link>
      </Button>
    </div>
  </section>
</template>
