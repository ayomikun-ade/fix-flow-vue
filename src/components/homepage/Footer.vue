<script setup lang="ts">
const currentYear = new Date().getFullYear();
</script>

<template>
  <footer class="w-full bg-[#1d1d1d] text-white mt-12">
    <div class="max-w-[1440px] mx-auto p-4 py-12">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
        <!-- Brand Section -->
        <div class="flex flex-col gap-3">
          <h3 class="font-roboto font-bold text-2xl">FixFlow</h3>
          <p class="text-neutral-300 text-sm">
            Your go-to ticketing system for seamless issue resolution.
          </p>
        </div>

        <!-- Product Links -->
        <div class="flex flex-col gap-3">
          <h4 class="font-roboto font-semibold text-lg">Product</h4>
          <ul class="flex flex-col gap-2 text-neutral-300 text-sm">
            <li>
              <a href="#features" class="hover:text-white transition-colors">
                Features
              </a>
            </li>
            <li>
              <a href="#pricing" class="hover:text-white transition-colors">
                Pricing
              </a>
            </li>
            <li>
              <a
                href="#integrations"
                class="hover:text-white transition-colors"
              >
                Integrations
              </a>
            </li>
            <li>
              <a href="#changelog" class="hover:text-white transition-colors">
                Changelog
              </a>
            </li>
          </ul>
        </div>

        <!-- Company Links -->
        <div class="flex flex-col gap-3">
          <h4 class="font-roboto font-semibold text-lg">Company</h4>
          <ul class="flex flex-col gap-2 text-neutral-300 text-sm">
            <li>
              <a href="#about" class="hover:text-white transition-colors">
                About Us
              </a>
            </li>
            <li>
              <a href="#careers" class="hover:text-white transition-colors">
                Careers
              </a>
            </li>
            <li>
              <a href="#blog" class="hover:text-white transition-colors">
                Blog
              </a>
            </li>
            <li>
              <a href="#contact" class="hover:text-white transition-colors">
                Contact
              </a>
            </li>
          </ul>
        </div>

        <!-- Support Links -->
        <div class="flex flex-col gap-3">
          <h4 class="font-roboto font-semibold text-lg">Support</h4>
          <ul class="flex flex-col gap-2 text-neutral-300 text-sm">
            <li>
              <a href="#help" class="hover:text-white transition-colors">
                Help Center
              </a>
            </li>
            <li>
              <a href="#docs" class="hover:text-white transition-colors">
                Documentation
              </a>
            </li>
            <li>
              <a href="#api" class="hover:text-white transition-colors">
                API Reference
              </a>
            </li>
            <li>
              <a href="#status" class="hover:text-white transition-colors">
                Status
              </a>
            </li>
          </ul>
        </div>
      </div>

      <!-- Bottom Section -->
      <div
        class="border-t border-neutral-700 mt-8 pt-8 flex flex-col md:flex-row justify-between items-center gap-4"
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
