<script setup lang="ts">
import type { NavigationMenuItem } from "@nuxt/ui"

const items = computed<NavigationMenuItem[]>(() => [
  {
    label: "Home",
    to: "/",
  },
])
</script>

<template>
  <UHeader>
    <UNavigationMenu :items="items" />
  </UHeader>
</template>
