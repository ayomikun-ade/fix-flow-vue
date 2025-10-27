<script setup lang="ts">
const currentYear = new Date().getFullYear();
</script>

<template>
  <footer
    class="bg-[#1d1d1d] text-white py-3 md:py-6 px-4 mt-16 md:absolute bottom-0 w-full"
  >
    <div class="max-w-container mx-auto">
      <div
        class="text-center text-sm text-neutral-400 flex flex-col md:flex-row justify-between items-center gap-2"
      >
        <p class="text-neutral-400 text-sm">
          © {{ currentYear }} FixFlow. All rights reserved.
        </p>
        <div class="flex gap-6">
          <a
            href="#privacy"
            class="text-neutral-400 hover:text-white text-sm transition-colors"
          >
            Privacy Policy
          </a>
          <a
            href="#terms"
            class="text-neutral-400 hover:text-white text-sm transition-colors"
          >
            Terms of Service
          </a>
        </div>
      </div>
    </div>
  </footer>
</template>
