<script setup lang="ts">
import { ref } from "vue";
const isMenuOpen = ref(false);
</script>

<template>
  <header class="absolute top-0 left-0 w-full z-50">
    <div class="flex items-center justify-between px-8 py-6">
      <NuxtLink class="text-white text-2xl font-bold"> sunnyside </NuxtLink>
      <nav>
        <ul class="flex items-center gap-8">
          <li>
            <NuxtLink
              class="text-white px-4 py-2.5 rounded-full transition-colors hover:bg-white hover:text-black router-link-active:bg-white router-link-active:text-black"
              >About</NuxtLink
            >
          </li>
          <li>
            <NuxtLink
              class="text-white px-4 py-2.5 rounded-full transition-colors hover:bg-white hover:text-black router-link-active:bg-white router-link-active:text-black"
              >Services</NuxtLink
            >
          </li>
          <li>
            <NuxtLink
              class="text-white px-4 py-2.5 rounded-full transition-colors hover:bg-white hover:text-black router-link-active:bg-white router-link-active:text-black"
              >Projects</NuxtLink
            >
          </li>
          <li>
            <NuxtLink
              class="text-white px-4 py-2.5 rounded-full transition-colors hover:bg-white hover:text-black router-link-active:bg-white router-link-active:text-black"
              >Contact</NuxtLink
            >
          </li>
        </ul>
      </nav>
    </div>
  </header>
</template>
