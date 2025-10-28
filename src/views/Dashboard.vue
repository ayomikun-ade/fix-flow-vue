<script setup lang="ts">
import { ref, onMounted } from "vue";
import { useRouter } from "vue-router";
import StatCard from "@/components/dashboard/StatCard.vue";
import { getTickets } from "@/lib/tickets";
import { getSession, isAuthenticated } from "@/lib/auth";
import { Button } from "@/components/ui/button";
import {
  Ticket,
  CheckCircle,
  Clock,
  XCircle,
  ArrowRight,
} from "lucide-vue-next";
import Circle from "@/assets/circle.svg";
import DashboardFooter from "@/components/dashboard/DashboardFooter.vue";
import Chart from "@/components/dashboard/Chart.vue";

const router = useRouter();
const session = getSession();

onMounted(() => {
  if (!isAuthenticated()) {
    router.push("/auth/login");
  }
});

const stats = ref({
  total: 0,
  open: 0,
  inProgress: 0,
  closed: 0,
});

onMounted(() => {
  const tickets = getTickets();
  stats.value = {
    total: tickets.length,
    open: tickets.filter((t) => t.status === "open").length,
    inProgress: tickets.filter((t) => t.status === "in_progress").length,
    closed: tickets.filter((t) => t.status === "closed").length,
  };
});
</script>

<template>
  <section class="flex flex-col max-w-[1440px] mx-auto px-4">
    <figure className="absolute inset-0 -z-10">
      <img
        :src="Circle"
        alt="Wavy background"
        className="h-full w-full object-cover max-md:object-right"
        aria-hidden="true"
      />
    </figure>
    <main class="flex-1">
      <div class="container-app py-12">
        <div class="mb-8">
          <h1 class="text-3xl font-roboto md:text-4xl font-bold mb-2">
            Welcome back, {{ session?.user.name }}!
          </h1>
          <p class="text-muted-foreground">
            Here's an overview of your ticket management system.
          </p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-12">
          <StatCard
            title="Total Tickets"
            :value="stats.total"
            :icon="Ticket"
            description="All tickets in the system"
          />
          <StatCard
            title="Open Tickets"
            :value="stats.open"
            :icon="Clock"
            description="Awaiting action"
          />
          <StatCard
            title="In Progress"
            :value="stats.inProgress"
            :icon="CheckCircle"
            description="Currently being worked on"
          />
          <StatCard
            title="Closed Tickets"
            :value="stats.closed"
            :icon="XCircle"
            description="Successfully resolved"
          />
        </div>

        <div class="bg-card border border-border rounded-xl p-8 shadow-sm">
          <div
            class="flex flex-col md:flex-row items-center justify-between gap-6"
          >
            <div>
              <h2 class="text-2xl font-roboto font-semibold mb-2">
                Manage Your Tickets
              </h2>
              <p class="text-muted-foreground">
                Create, view, edit, and delete tickets with ease.
              </p>
            </div>
            <Button size="lg" class="gap-2" @click="router.push('/tickets')">
              Go to Tickets
              <ArrowRight class="h-5 w-5" />
            </Button>
          </div>
        </div>

        <Chart />
      </div>
    </main>
  </section>
  <DashboardFooter />
</template>
