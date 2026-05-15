<script setup lang="ts">
const data = ref([
  {
    id: 1,
    thumb: "https://placehold.co/150x150",
    name: "A Horse With No Name",
    artist: "America",
  },
  {
    id: 2,
    thumb: "https://placehold.co/150x150",
    name: "A Horse With No Name",
    artist: "America",
  },
]);

definePageMeta({
  title: "Chansons",
});

const route = useRoute();
</script>

<template>
  <div class="p-4 space-y-4">
    <UHeader :toggle="false">
      <template #title>{{ route.meta.title }}</template>

      <template #right>
        <UButton
          size="lg"
          icon="heroicons:magnifying-glass-solid"
          variant="ghost"
          color="neutral"
        />
      </template>
    </UHeader>

    <div class="flex items-center w-full text-xs gap-2">
      <UButton
        size="sm"
        icon="material-symbols:sort-rounded"
        variant="ghost"
        color="neutral"
      />

      Toutes (1)

      <div class="flex items-center gap-2 ml-auto">
        Ajoutées

        <UButton
          size="sm"
          trailing-icon="heroicons:arrow-down"
          variant="ghost"
          color="neutral"
        />
      </div>
    </div>

    <UPageList class="space-y-5">
      <div
        v-for="item of data"
        :key="item.id"
        class="flex items-center w-full text-sm gap-3"
      >
        <img
          :src="item.thumb"
          :alt="item.name"
          class="size-12 object-cover rounded-md"
        />

        <div>
          <div class="truncate font-semibold">
            {{ item.name }}
          </div>
          <div class="truncate text-dimmed text-xs">
            {{ item.artist }}
          </div>
        </div>

        <UButton
          size="sm"
          icon="solar:menu-dots-bold"
          variant="link"
          color="neutral"
          class="rotate-90 ml-auto"
        />
      </div>
    </UPageList>
  </div>
</template>
