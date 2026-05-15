<script setup lang="ts">
defineProps<{
  title: string;
}>();
</script>

<template>
  <UHeader>
    <template #title>
      <h1 class="text-xl font-bold">{{ title }}</h1>
    </template>

    <template #right>
      <slot #right />
    </template>
  </UHeader>
</template>
