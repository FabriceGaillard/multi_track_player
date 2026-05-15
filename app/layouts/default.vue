<template>
  <div class="flex flex-col h-screen">
    <img src="/assets/tmp/top.png" />

    <UMain class="min-h-none grow px-4 flex flex-col">
      <slot />
    </UMain>
    <img src="/assets/tmp/bottom.png" />
  </div>
</template>
