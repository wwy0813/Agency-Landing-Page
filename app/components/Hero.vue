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
      class="absolute inset-0 flex flex-col gap-6 items-center justify-center -translate-y-40"
    >
      <p
        class="font-fraunces font-black text-white text-3xl md:text-5xl tracking-[0.15em] text-center px-6"
      >
        WE ARE CREATIVES
      </p>
      <img src="/images/icon-arrow-down.svg" alt="箭头" />
    </div>
  </section>
</template>
