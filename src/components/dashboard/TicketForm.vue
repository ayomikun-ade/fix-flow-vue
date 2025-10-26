<script setup lang="ts">
import { toTypedSchema } from "@vee-validate/zod";
import { useForm } from "vee-validate";
import { ticketSchema, type TicketFormData } from "@/lib/schema";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Textarea } from "@/components/ui/textarea";
import {
  FormControl,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form";
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";
import type { Ticket } from "@/lib/types";

interface TicketFormProps {
  ticket?: Ticket;
  isLoading?: boolean;
}

const props = withDefaults(defineProps<TicketFormProps>(), {
  isLoading: false,
});

const emit = defineEmits<{
  submit: [data: TicketFormData];
  cancel: [];
}>();

const formSchema = toTypedSchema(ticketSchema);

const { handleSubmit } = useForm({
  validationSchema: formSchema,
  initialValues: {
    title: props.ticket?.title || "",
    description: props.ticket?.description || "",
    status: props.ticket?.status || "open",
    priority: props.ticket?.priority || "medium",
  },
  validateOnMount: false,
});

const onSubmit = handleSubmit((values) => {
  emit("submit", values);
});
</script>

<template>
  <form @submit="onSubmit" class="space-y-6">
    <FormField
      v-slot="{ componentField }"
      name="title"
      :validate-on-blur="false"
      :validate-on-change="false"
      :validate-on-input="false"
      :validate-on-model-update="false"
    >
      <FormItem>
        <FormLabel>Title *</FormLabel>
        <FormControl>
          <Input
            type="text"
            placeholder="Enter ticket title"
            v-bind="componentField"
          />
        </FormControl>
        <FormMessage />
      </FormItem>
    </FormField>

    <FormField
      v-slot="{ componentField }"
      name="description"
      :validate-on-blur="false"
      :validate-on-change="false"
      :validate-on-input="false"
      :validate-on-model-update="false"
    >
      <FormItem>
        <FormLabel>Description</FormLabel>
        <FormControl>
          <Textarea
            placeholder="Provide additional details about the ticket"
            class="min-h-[120px]"
            v-bind="componentField"
          />
        </FormControl>
        <FormMessage />
      </FormItem>
    </FormField>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
      <FormField
        v-slot="{ componentField }"
        name="status"
        :validate-on-blur="false"
        :validate-on-change="false"
        :validate-on-input="false"
        :validate-on-model-update="false"
      >
        <FormItem>
          <FormLabel>Status *</FormLabel>
          <Select v-bind="componentField">
            <FormControl>
              <SelectTrigger class="w-full">
                <SelectValue placeholder="Select status" />
              </SelectTrigger>
            </FormControl>
            <SelectContent>
              <SelectItem value="open">Open</SelectItem>
              <SelectItem value="in_progress">In Progress</SelectItem>
              <SelectItem value="closed">Closed</SelectItem>
            </SelectContent>
          </Select>
          <FormMessage />
        </FormItem>
      </FormField>

      <FormField
        v-slot="{ componentField }"
        name="priority"
        :validate-on-blur="false"
        :validate-on-change="false"
        :validate-on-input="false"
        :validate-on-model-update="false"
      >
        <FormItem>
          <FormLabel>Priority</FormLabel>
          <Select v-bind="componentField">
            <FormControl>
              <SelectTrigger class="w-full">
                <SelectValue placeholder="Select priority" />
              </SelectTrigger>
            </FormControl>
            <SelectContent>
              <SelectItem value="low">Low</SelectItem>
              <SelectItem value="medium">Medium</SelectItem>
              <SelectItem value="high">High</SelectItem>
              <SelectItem value="urgent">Urgent</SelectItem>
            </SelectContent>
          </Select>
          <FormMessage />
        </FormItem>
      </FormField>
    </div>

    <div class="flex gap-4 justify-end">
      <Button
        type="button"
        variant="outline"
        @click="emit('cancel')"
        :disabled="isLoading"
      >
        Cancel
      </Button>
      <Button type="submit" :disabled="isLoading">
        {{
          isLoading ? "Saving..." : ticket ? "Update Ticket" : "Create Ticket"
        }}
      </Button>
    </div>
  </form>
</template>
