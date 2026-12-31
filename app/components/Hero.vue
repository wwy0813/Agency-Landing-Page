<template>
  <section class="relative w-full h-screen overflow-hidden">
    <img
      src="/images/desktop/image-header.jpg"
      alt=""
      class="absolute inset-0 object-cover w-full h-full hidden md:block"
    />
    <img
      src="/images/mobile/image-header.jpg"
      alt=""
      class="absolute inset-0 object-cover w-full h-full block md:hidden"
    />
    <AppHeader />
    <div
      class="absolute inset-0 flex flex-col gap-6 items-center justify-center"
    >
      <p
        class="font-fraunces font-black text-white text-5xl md:text-7xl tracking-[0.15em] text-center px-6 py-8"
      >
        WE ARE CREATIVES
      </p>
      <img src="/images/icon-arrow-down.svg" alt="箭头" class="w-12 mt-40" />
    </div>
  </section>
</template>
