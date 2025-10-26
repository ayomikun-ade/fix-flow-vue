<script setup lang="ts">
import { computed, ref, watch } from "vue";
import { useRouter, useRoute } from "vue-router";
import { Button } from "@/components/ui/button";
import { LogOut } from "lucide-vue-next";
import { isAuthenticated, logout } from "@/lib/auth";
import { toast } from "vue-sonner";
import Logo from "@/assets/workflow.svg";

const router = useRouter();
const route = useRoute();

const authState = ref(isAuthenticated());
const authenticated = computed(() => authState.value);

watch(
  () => route.path,
  () => {
    authState.value = isAuthenticated();
  }
);

const handleLogout = () => {
  logout();
  authState.value = false;
  toast.success("Logged out successfully");
  router.push("/");
};
</script>

<template>
  <header
    class="w-full text-white bg-[#1d1d1d] backdrop-blur-sm shadow sticky top-0 z-20"
  >
    <nav
      class="max-w-[1440px] mx-auto p-4 flex justify-between items-center gap-2"
    >
      <router-link to="/" class="flex items-center gap-2">
        <img
          :src="Logo"
          alt="FixFlow Logo"
          class="w-6 h-auto"
          aria-hidden="true"
        />
        <h3 class="font-roboto font-bold text-3xl max-md:hidden">FixFlow</h3>
      </router-link>
      <div v-if="authenticated" class="flex items-center gap-4">
        <router-link to="/dashboard">
          <button
            :class="[
              'hover:opacity-75 hover:cursor-pointer text-sm',
              route.path === '/dashboard'
                ? 'font-medium underline underline-offset-4'
                : '',
            ]"
          >
            Dashboard
          </button>
        </router-link>
        <router-link to="/tickets">
          <button
            :class="[
              'hover:opacity-75 hover:cursor-pointer text-sm',
              route.path === '/tickets'
                ? 'font-medium underline underline-offset-4'
                : '',
            ]"
          >
            Tickets
          </button>
        </router-link>
        <Button variant="secondary" @click="handleLogout" class="gap-2">
          <LogOut class="h-4 w-4 max-md:hidden" />
          Logout
        </Button>
      </div>
      <div v-else>
        <Button variant="secondary" as-child>
          <router-link to="/auth/signup">Get Started</router-link>
        </Button>
      </div>
    </nav>
  </header>
</template>
