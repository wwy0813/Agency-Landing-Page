<script setup lang="ts">
import { ref } from "vue";
const isMenuOpen = ref(false);
const navlinks = [
  { label: "About", to: "/about" },
  { label: "Services", to: "/services" },
  { label: "Projects", to: "/projects" },
  { label: "Contact", to: "/contact" },
];
</script>

<template>
  <header class="absolute top-0 left-0 w-full z-50">
    <div class="flex items-center justify-between px-8 py-6">
      <!-- <NuxtLink class="text-white text-2xl font-bold"> sunnyside </NuxtLink> -->
      <img src="/images/logo.svg" alt="logo" />
      <nav class="hidden md:block">
        <ul class="flex items-center gap-8">
          <li v-for="link in navlinks" :key="link.to">
            <NuxtLink
              :to="link.to"
              class="font-barlow font-semibold text-white px-4 py-2.5 rounded-full transition-colors hover:bg-white hover:text-black router-link-active:bg-white router-link-active:text-black"
            >
              {{ link.label }}
            </NuxtLink>
          </li>
        </ul>
      </nav>
      <!-- <nav>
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
      </nav> -->
      <button
        class="block md:hidden text-white"
        type="button"
        aria-label="打开导航栏"
        @click="isMenuOpen = !isMenuOpen"
      >
        <img src="/images/icon-hamburger.svg" alt="菜单栏" />
      </button>
    </div>
    <div
      v-if="isMenuOpen"
      class="md:hidden mx-6 mt-2 rounded-2xl bg-white shadow-lg relative"
    >
      <ul class="relative flex flex-col gap-5 px-6 py-8 text-center">
        <li v-for="link in navlinks" :key="link.to">
          <NuxtLink
            :to="link.to"
            class="inline-block font-barlow font-semibold text-[hsl(232,10%,55%)] text-center px-3 py-2.5 rounded-full transition-colors hover:bg-[hsl(51,100%,49%)] hover:text-[hsl(212,27%,19%)] router-link-active:bg-white router-link-active:text-black"
            @click="isMenuOpen = false"
          >
            {{ link.label }}
          </NuxtLink>
        </li>
      </ul>
    </div>
  </header>
</template>
