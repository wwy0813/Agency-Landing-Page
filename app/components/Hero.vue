<template>
  <section class="relative w-full h-screen overflow-hidden">
    <img
      src="/images/desktop/image-header.jpg"
      alt=""
      class="w-full h-auto hidden md:block"
    />
    <img
      src="/images/mobile/image-header.jpg"
      alt=""
      class="w-full h-auto block md:hidden"
    />
    <AppHeader />
    <div
      class="absolute inset-0 flex flex-col gap-6 items-center justify-center -translate-y-40"
    >
      <p
        class="text-white text-3xl md:text-5xl font-bold tracking-wide tet-center px-6"
      >
        WE ARE CREATIVES
      </p>
      <img src="/images/icon-arrow-down.svg" alt="箭头" />
    </div>
  </section>
</template>
