<template>
  <div class="min-h-screen flex flex-col justify-center">
    <div class="grid grid-cols-2 md:grid-cols-4">
      <div>
        <img
          src="/images/desktop/image-gallery-milkbottles.jpg"
          alt=""
          class="w-full h-auto hidden md:block"
        />
        <img
          src="/images/mobile/image-gallery-milkbottles.jpg"
          alt=""
          class="w-full h-auto block md:hidden"
        />
      </div>
      <div>
        <img
          src="/images/desktop/image-gallery-orange.jpg"
          alt=""
          class="w-full h-auto hidden md:block"
        />
        <img
          src="/images/mobile/image-gallery-orange.jpg"
          alt=""
          class="w-full h-auto block md:hidden"
        />
      </div>
      <div>
        <img
          src="/images/desktop/image-gallery-cone.jpg"
          alt=""
          class="w-full h-auto hidden md:block"
        />
        <img
          src="/images/mobile/image-gallery-cone.jpg"
          alt=""
          class="w-full h-auto block md:hidden"
        />
      </div>
      <div>
        <img
          src="/images/desktop/image-gallery-sugarcubes.jpg"
          alt=""
          class="w-full h-auto hidden md:block"
        />
        <img
          src="/images/mobile/image-gallery-sugar-cubes.jpg"
          alt=""
          class="w-full h-auto block md:hidden"
        />
      </div>
    </div>
    <div class="bg-[hsl(170,38%,71%)] flex-1 flex flex-col justify-center">
      <p class="text-center font-bold text-3xl text-[hsl(167,40%,24%)]">
        sunnyside
      </p>
      <div class="flex items-center justify-center py-6">
        <ul class="flex flex-row gap-8 text-[hsl(167,40%,24%)]">
          <li>About</li>
          <li>Services</li>
          <li>Project</li>
        </ul>
      </div>
      <div class="flex items-center justify-center py-12 gap-6">
        <img src="/images/icon-facebook.svg" alt="" />
        <img src="/images/icon-instagram.svg" alt="" />
        <img src="/images/icon-twitter.svg" alt="" />
        <img src="/images/icon-pinterest.svg" alt="" />
      </div>
    </div>
  </div>
</template>
