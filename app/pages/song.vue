<script setup lang="ts">
import AppsIcon from "~/components/icons/apps-icon.vue";
import MetronomeIcon from "~/components/icons/metronome-icon.vue";
import MinusIcon from "~/components/icons/minus-icon.vue";
import NextIcon from "~/components/icons/next-icon.vue";
import PlayIcon from "~/components/icons/play-icon.vue";
import PlusIcon from "~/components/icons/plus-icon.vue";
import QuoteIcon from "~/components/icons/quote-icon.vue";
import SidebarIcon from "~/components/icons/sidebar-icon.vue";

const data = ref({
  name: "A Horse With No Name (Official Audio)",
  artist: "America",
  duration: 225,
  bpm: 120,
  stems: [
    {
      id: 1,
      name: "Guitar",
      icon: "heroicons:musical-note",
      url: "https://example.com/guitar.mp3",
    },
    {
      id: 2,
      name: "Vocals",
      icon: "heroicons:musical-note",
      url: "https://example.com/vocals.mp3",
    },
    {
      id: 3,
      name: "Drums",
      icon: "heroicons:musical-note",
      url: "https://example.com/drums.mp3",
    },
  ],
});

definePageMeta({
  title: data.value.name,
});

const route = useRoute();
</script>

<template>
  <div class="flex flex-col grow gap-6">
    <UHeader
      :ui="{
        root: 'h-auto py-2',
        left: 'text-[16px] font-semibold grow overflow-hidden',
      }"
    >
      <template #left>
        <UButton
          icon="heroicons:chevron-down-solid"
          variant="ghost"
          color="neutral"
        />
        <div class="overflow-hidden grow whitespace-nowrap relative">
          <div
            class="bg-linear-to-r from-black to-transparent h-full w-4 absolute z-1"
          />
          <div class="animate-marquee-bounce">
            {{ route.meta.title }}
          </div>
          <div
            class="bg-linear-to-r from-transparent to-black h-full w-4 right-0 absolute z-1"
          />
        </div>
      </template>

      <template #right>
        <UButton
          size="lg"
          icon="solar:settings-outline"
          variant="ghost"
          color="neutral"
        />
      </template>
    </UHeader>
    <div class="grow space-y-6">
      <div
        v-for="stem of data.stems"
        :key="stem.id"
        class="flex items-center gap-4"
      >
        <UButton
          :ui="{
            leadingIcon: ' size-5.5',
          }"
          :icon="stem.icon"
          variant="ghost"
          color="neutral"
        />
        <USlider size="xs" :model-value="70" />
        <UButton
          icon="solar:menu-dots-bold"
          variant="link"
          color="neutral"
          class="rotate-90"
        />
      </div>
    </div>

    <div class>
      <USlider size="xxs" color="player" />
      <div class="text-xs text-muted relative top-2">
        <span class="absolute">0:00</span>
        <span class="absolute right-0"
          >-{{ Math.floor(data.duration / 60) }}:{{
            String(data.duration % 60).padStart(2, "0")
          }}</span
        >
      </div>
    </div>

    <div class="flex items-center justify-around">
      <UButton variant="link" color="neutral" class="text-white">
        <template #leading> <MetronomeIcon /></template>
      </UButton>
      <div class="flex items-center gap-3">
        <UButton variant="link" color="neutral" class="text-white">
          <template #leading> <NextIcon class="rotate-180" /></template>
        </UButton>
        <UButton variant="link" color="neutral" class="text-white">
          <template #leading> <PlayIcon /></template>
        </UButton>
        <UButton variant="link" color="neutral" class="text-white">
          <template #leading> <NextIcon /></template>
        </UButton>
      </div>
      <UButton variant="link" color="neutral" class="text-white">
        <template #leading> <MetronomeIcon /></template>
      </UButton>
    </div>

    <div class="flex items-center justify-around px-7 pb-6">
      <UButton size="xl" variant="link" color="neutral" class="text-white">
        <template #leading> <QuoteIcon class="size-5" /></template>
      </UButton>
      <UButton size="xl" variant="link" color="neutral" class="text-white">
        <template #leading> <SidebarIcon class="size-5" /></template>
      </UButton>
      <UButton size="xl" variant="link" color="neutral" class="text-white">
        <template #leading> <AppsIcon class="size-5" /></template>
      </UButton>
    </div>

    <UDrawer
      :open="true"
      :ui="{
        body: 'text-xs space-y-6',
      }"
    >
      <template #body>
        <div class="font-semibold text-sm text-center">
          Métronome Intelligent
        </div>
        <USwitch size="xl" class="absolute right-0 top-0" />

        <div class="flex gap-4">
          <div class="flex-[3]">
            Volume
            <USlider size="xs" class="py-6" :model-value="70" />
          </div>

          <div class="flex-1 flex flex-col items-center">
            G et D
            <USlider size="xs" class="py-6" :model-value="50" />
          </div>
        </div>

        <div class="space-y-4">
          <div>Subdivision</div>
          <div class="flex gap-4">
            <UButton
              label="0.5x"
              variant="subtle"
              color="neutral"
              class="flex-1 p-2.5 flex justify-center text-xs font-semibold"
            />
            <UButton
              label="1x"
              variant="solid"
              color="neutral"
              class="flex-1 p-2.5 flex justify-center text-xs font-semibold"
            />
            <UButton
              label="2x"
              variant="subtle"
              color="neutral"
              class="flex-1 p-2.5 flex justify-center text-xs font-semibold"
            />
          </div>
        </div>

        <USeparator class="w-full" color="primary" />

        <div class="flex flex-col items-center gap-4">
          Allegro
          <div
            class="rounded-full text-semibold size-11.5 font-semibold flex items-center justify-center bg-red-500"
          >
            {{ data.bpm }}
          </div>

          <div class="flex items-center">
            <UButton
              size="xl"
              variant="link"
              color="neutral"
              class="text-white"
            >
              <template #leading> <MinusIcon class="size-5" /></template>
            </UButton>

            <div class="flex items-center relative">
              <div
                class="h-10 w-0.5 bg-red-500 rounded-full absolute left-[50%] translate-x-[-50%]"
              />
              <div class="relative overflow-hidden w-50">
                <div
                  class="absolute w-full h-full bg-linear-to-r from-elevated via-transparent to-elevated"
                ></div>
                <div class="flex gap-2">
                  <div
                    v-for="i in 100"
                    :key="i"
                    class="h-8.75 w-0.5 bg-red-500/50 rounded-full shrink-0"
                  />
                </div>
              </div>
            </div>

            <UButton
              size="xl"
              variant="link"
              color="neutral"
              class="text-white"
            >
              <template #leading> <PlusIcon class="size-5" /></template>
            </UButton>
          </div>

          <UButton
            label="Revenir à l'original"
            variant="link"
            size="sm"
            color="neutral"
          />
        </div>
      </template>
    </UDrawer>
  </div>
</template>
