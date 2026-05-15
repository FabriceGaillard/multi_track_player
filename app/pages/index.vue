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
  title: "Profil",
});

const user = {
  name: "John Doe",
  email: "john.doe@gmail.com",
  avatar: "https://placehold.co/150x150",
};

const route = useRoute();
</script>

<template>
  <div class="py-4 space-y-4">
    <UHeader :toggle="false">
      <template #title>{{ route.meta.title }}</template>

      <template #right>
        <UButton
          size="lg"
          icon="solar:settings-outline"
          variant="ghost"
          color="neutral"
        />
      </template>
    </UHeader>

    <div class="flex flex-col items-center gap-4">
      <div class="flex justify-center relative">
        <img :src="user.avatar" class="size-20 rounded-full" />

        <UBadge
          class="rounded-full absolute -bottom-1.5"
          label="Pro"
          color="neutral"
        />
      </div>

      <div class="text-2xl font-semibold">
        {{ user.name }}
      </div>

      <div class="text-dimmed text-sm -mt-2">
        {{ user.email }}
      </div>
    </div>
  </div>
</template>
