<script lang="ts" setup>
import type { ToasterProps } from "vue-sonner"
import { Toaster as Sonner } from "vue-sonner"
import {
  CircleCheck,
  Info,
  Loader2,
  OctagonX,
  TriangleAlert,
} from "lucide-vue-next"
import { h } from "vue"

const props = defineProps<ToasterProps>()

const customIcons = {
  success: h(CircleCheck, { class: "size-4" }),
  info: h(Info, { class: "size-4" }),
  warning: h(TriangleAlert, { class: "size-4" }),
  error: h(OctagonX, { class: "size-4" }),
  loading: h(Loader2, { class: "size-4 animate-spin" }),
}
</script>

<template>
  <Sonner
    class="toaster group"
    v-bind="props"
    :icons="customIcons"
    :style="{
      '--normal-bg': 'var(--popover)',
      '--normal-text': 'var(--popover-foreground)',
      '--normal-border': 'var(--border)',
      '--border-radius': 'var(--radius)',
    }"
  />
</template>
