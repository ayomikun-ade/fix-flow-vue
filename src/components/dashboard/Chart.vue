<script setup lang="ts">
import { computed } from "vue";
import { BarChart } from "@/components/ui/chart-bar";
import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from "@/components/ui/card";
import { getTickets } from "@/lib/tickets";

// Get real ticket stats
const tickets = getTickets();

const data = computed(() => {
  const openCount = tickets.filter((t) => t.status === "open").length;
  const inProgressCount = tickets.filter(
    (t) => t.status === "in_progress"
  ).length;
  const closedCount = tickets.filter((t) => t.status === "closed").length;

  return [
    { status: "Open", tickets: openCount },
    { status: "In Progress", tickets: inProgressCount },
    { status: "Closed", tickets: closedCount },
  ];
});
</script>

<template>
  <Card
    className="max-w-md mx-auto mt-12 border border-border px-4 py-6 rounded-lg shadow-sm"
  >
    <CardHeader>
      <CardTitle class="font-roboto">Ticket Analysis</CardTitle>
      <CardDescription>Summary of user tickets</CardDescription>
    </CardHeader>
    <CardContent>
      <BarChart
        index="status"
        :data="data"
        :categories="['tickets']"
        :colors="['#1d1d1d']"
        :y-formatter="
          (tick) => {
            return typeof tick === 'number'
              ? new Intl.NumberFormat('us').format(tick).toString()
              : '';
          }
        "
        :show-x-axis="true"
        :show-y-axis="true"
        :rounded-corners="4"
      />
    </CardContent>
    <CardFooter className="flex-col items-start gap-2 text-sm">
      <div className="text-muted-foreground leading-none mt-2">
        Showing your total tickets across all statuses
      </div>
    </CardFooter>
  </Card>
</template>
