<script setup lang="ts">
import type { Ticket } from "@/lib/types";
import { Button } from "@/components/ui/button";
import { Badge } from "@/components/ui/badge";
import { Pencil, Trash2, Calendar } from "lucide-vue-next";
import { format } from "date-fns";

interface TicketCardProps {
  ticket: Ticket;
}

defineProps<TicketCardProps>();

const emit = defineEmits<{
  edit: [ticket: Ticket];
  delete: [id: string];
}>();

const statusConfig = {
  open: {
    label: "Open",
    className: "bg-[#15803D] text-white",
  },
  in_progress: {
    label: "In Progress",
    className: "bg-[#FACC15] text-white",
  },
  closed: {
    label: "Closed",
    className: "bg-[#A1A1AA] text-white",
  },
};

const priorityConfig = {
  low: { label: "Low", className: "bg-muted text-muted-foreground" },
  medium: {
    label: "Medium",
    className: "bg-blue-100 text-blue-800 dark:bg-blue-900 dark:text-blue-200",
  },
  high: {
    label: "High",
    className:
      "bg-orange-100 text-orange-800 dark:bg-orange-900 dark:text-orange-200",
  },
  urgent: {
    label: "Urgent",
    className: "bg-red-100 text-red-800 dark:bg-red-900 dark:text-red-200",
  },
};
</script>

<template>
  <div
    class="bg-card border border-border rounded-xl p-6 shadow-sm hover:shadow-md transition-all"
  >
    <div class="flex items-start justify-between mb-4">
      <div class="flex-1">
        <h3 class="text-lg font-semibold mb-2">{{ ticket.title }}</h3>
        <p
          v-if="ticket.description"
          class="text-sm text-muted-foreground line-clamp-2"
        >
          {{ ticket.description }}
        </p>
      </div>
    </div>

    <div class="flex flex-wrap gap-2 mb-4">
      <Badge :class="statusConfig[ticket.status].className">
        {{ statusConfig[ticket.status].label }}
      </Badge>
      <Badge
        v-if="ticket.priority"
        variant="outline"
        :class="priorityConfig[ticket.priority].className"
      >
        {{ priorityConfig[ticket.priority].label }}
      </Badge>
    </div>

    <div class="flex items-center justify-between">
      <div class="flex items-center gap-2 text-xs text-muted-foreground">
        <Calendar class="h-3 w-3" />
        <span>{{ format(new Date(ticket.updatedAt), "MMM d, yyyy") }}</span>
      </div>

      <div class="flex gap-2">
        <Button
          size="sm"
          variant="outline"
          @click="emit('edit', ticket)"
          class="gap-2"
        >
          <Pencil class="h-4 w-4" />
          Edit
        </Button>
        <Button
          size="sm"
          variant="destructive"
          @click="emit('delete', ticket.id)"
          class="gap-2"
        >
          <Trash2 class="h-4 w-4" />
          Delete
        </Button>
      </div>
    </div>
  </div>
</template>
