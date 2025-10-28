<script setup lang="ts">
import { ref, computed, onMounted } from "vue";
import { useRouter } from "vue-router";
import TicketCard from "@/components/dashboard/TicketCard.vue";
import TicketForm from "@/components/dashboard/TicketForm.vue";
import {
  getTickets,
  createTicket,
  updateTicket,
  deleteTicket,
} from "@/lib/tickets";
import type { Ticket } from "@/lib/types";
import type { TicketFormData } from "@/lib/schema";
import { Button } from "@/components/ui/button";
import {
  Dialog,
  DialogContent,
  DialogHeader,
  DialogTitle,
} from "@/components/ui/dialog";
import {
  AlertDialog,
  AlertDialogCancel,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogHeader,
  AlertDialogTitle,
} from "@/components/ui/alert-dialog";
import { Plus, Search } from "lucide-vue-next";
import { toast } from "vue-sonner";
import { Input } from "@/components/ui/input";
import { isAuthenticated } from "@/lib/auth";
import Circle from "@/assets/circle.svg";
import DashboardFooter from "@/components/dashboard/DashboardFooter.vue";

const tickets = ref<Ticket[]>([]);
const searchQuery = ref("");
const isFormOpen = ref(false);
const editingTicket = ref<Ticket | undefined>();
const deleteConfirm = ref<string | null>(null);
const isLoading = ref(false);
const router = useRouter();

const filteredTickets = computed(() => {
  if (searchQuery.value.trim() === "") {
    return tickets.value;
  }
  const query = searchQuery.value.toLowerCase();
  return tickets.value.filter(
    (ticket) =>
      ticket.title.toLowerCase().includes(query) ||
      ticket.description?.toLowerCase().includes(query) ||
      ticket.status.toLowerCase().includes(query)
  );
});

onMounted(() => {
  if (!isAuthenticated()) {
    router.push("/auth/login");
  }
});

const loadTickets = () => {
  const loadedTickets = getTickets();
  tickets.value = loadedTickets;
};

onMounted(() => {
  loadTickets();
});

const handleSubmit = async (data: TicketFormData) => {
  isLoading.value = true;
  try {
    if (editingTicket.value) {
      updateTicket({
        id: editingTicket.value.id,
        title: data.title,
        description: data.description,
        status: data.status,
        priority: data.priority,
      });
      toast.success("Ticket updated successfully");
    } else {
      createTicket({
        title: data.title,
        description: data.description,
        status: data.status,
        priority: data.priority,
      });
      toast.success("Ticket created successfully");
    }
    loadTickets();
    isFormOpen.value = false;
    editingTicket.value = undefined;
  } catch (error) {
    toast.error(error instanceof Error ? error.message : "Operation failed");
  } finally {
    isLoading.value = false;
  }
};

const handleEdit = (ticket: Ticket) => {
  editingTicket.value = ticket;
  isFormOpen.value = true;
};

const handleDelete = (id: string) => {
  console.log("Requesting delete for ticket with ID:", id);
  deleteConfirm.value = id;
};

const confirmDelete = async () => {
  console.log("Deleting ticket with ID:", deleteConfirm.value);
  if (deleteConfirm.value) {
    try {
      await deleteTicket(deleteConfirm.value);
      await loadTickets();
      toast.success("Ticket deleted successfully");
    } catch (error) {
      toast.error(
        error instanceof Error ? error.message : "Failed to delete ticket"
      );
    } finally {
      deleteConfirm.value = null;
    }
  }
};

const handleCreateNew = () => {
  editingTicket.value = undefined;
  isFormOpen.value = true;
};

const handleCloseForm = () => {
  isFormOpen.value = false;
  editingTicket.value = undefined;
};
</script>

<template>
  <div class="flex flex-col max-w-[1440px] mx-auto px-4">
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
        <div
          class="flex flex-col md:flex-row items-start md:items-center justify-between gap-4 mb-8"
        >
          <div>
            <h1 class="text-3xl md:text-4xl font-roboto font-bold mb-2">
              Ticket Management
            </h1>
            <p class="text-muted-foreground">
              Create, view, edit, and manage all your tickets in one place.
            </p>
          </div>
          <Button @click="handleCreateNew" size="lg" class="gap-2">
            <Plus class="h-5 w-5" />
            Create Ticket
          </Button>
        </div>

        <div class="mb-6">
          <div class="relative max-w-md">
            <Search
              class="absolute left-3 top-1/2 -translate-y-1/2 h-4 w-4 text-muted-foreground"
            />
            <Input
              v-model="searchQuery"
              placeholder="Search tickets by title, description, or status..."
              class="pl-10"
            />
          </div>
        </div>

        <div
          v-if="filteredTickets.length === 0"
          class="bg-card border border-border rounded-xl p-12 text-center shadow-sm"
        >
          <div
            class="w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4"
          >
            <Plus class="h-8 w-8 text-primary-foreground" />
          </div>
          <h3 class="text-xl font-semibold mb-2">
            {{ searchQuery ? "No tickets found" : "No tickets yet" }}
          </h3>
          <p class="text-muted-foreground mb-6">
            {{
              searchQuery
                ? "Try adjusting your search query"
                : "Get started by creating your first ticket"
            }}
          </p>
          <Button v-if="!searchQuery" @click="handleCreateNew" class="gap-2">
            <Plus class="h-5 w-5" />
            Create Your First Ticket
          </Button>
        </div>
        <div
          v-else
          class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"
        >
          <TicketCard
            v-for="ticket in filteredTickets"
            :key="ticket.id"
            :ticket="ticket"
            @edit="handleEdit"
            @delete="handleDelete"
          />
        </div>
      </div>
    </main>

    <Dialog v-model:open="isFormOpen" class="px-4">
      <DialogContent class="max-w-2xl">
        <DialogHeader>
          <DialogTitle>
            {{ editingTicket ? "Edit Ticket" : "Create New Ticket" }}
          </DialogTitle>
        </DialogHeader>
        <TicketForm
          :ticket="editingTicket"
          :is-loading="isLoading"
          @submit="handleSubmit"
          @cancel="handleCloseForm"
        />
      </DialogContent>
    </Dialog>

    <AlertDialog
      :open="deleteConfirm !== null"
      @update:open="(open: boolean) => !open && (deleteConfirm = null)"
    >
      <AlertDialogContent>
        <AlertDialogHeader>
          <AlertDialogTitle>Are you sure?</AlertDialogTitle>
          <AlertDialogDescription>
            This action cannot be undone. This will permanently delete the
            ticket.
          </AlertDialogDescription>
        </AlertDialogHeader>
        <AlertDialogFooter>
          <AlertDialogCancel>Cancel</AlertDialogCancel>
          <Button @click="confirmDelete" variant="destructive"> Delete </Button>
        </AlertDialogFooter>
      </AlertDialogContent>
    </AlertDialog>
  </div>
  <div class="absolute bottom-0 left-0 right-0">
    <DashboardFooter />
  </div>
</template>

<style scoped></style>
