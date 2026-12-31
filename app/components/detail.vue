<template>
  <div>
    <div class="grid grid-cols-1 md:grid-cols-2">
      <div
        class="flex flex-col items-center justify-center h-full text-center px-8 gap-8"
      >
        <h2 class="font-fraunces font-black text-3xl">Transform your brand</h2>
        <p
          class="inline-block font-barlow font-semibold text-left text-[hsl(213,9%,39%)] px-6 md:px-16 max-w-xl text-[18px]"
        >
          We are a full-service creative agency specializing in helping brands
          grow fast. Engage your client through compelling visuals that do most
          of the marketing for you.
        </p>
        <p class="font-fraunces font-bold text-[18px]">LEARN MORE</p>
      </div>
      <div class="order-first md:order-none">
        <img
          src="/images/desktop/image-transform.jpg"
          alt=""
          class="w-full h-auto hidden md:block"
        />
        <img
          src="/images/mobile/image-transform.jpg"
          alt=""
          class="block w-full h-auto md:hidden"
        />
      </div>
    </div>
    <div class="grid grid-cols-1 md:grid-cols-2">
      <div>
        <img
          src="/images/desktop/image-stand-out.jpg"
          alt=""
          class="w-full h-auto hidden md:block"
        />
        <img
          src="/images/mobile/image-stand-out.jpg"
          alt=""
          class="block w-full h-auto md:hidden"
        />
      </div>
      <div
        class="flex flex-col items-center justify-center h-full px-8 text-center gap-8"
      >
        <h2 class="font-fraunces font-black text-3xl">
          Stand out to the right audiencce
        </h2>
        <p
          class="inline-block font-barlow font-semibold text-left text-[hsl(213,9%,39%)] px-6 md:px-16 max-w-xl text-[18px]"
        >
          Using a collaborative formula of designers,researchers,photographers,
          videographers,and copywriters,we'll build and extend your build in
          digital places.
        </p>
        <p class="font-fraunces font-bold text-[18px]">LEARN MODE</p>
      </div>
    </div>
    <div class="grid grid-cols-1 md:grid-cols-2 grid-rows-1">
      <div
        class="relative w-full bg-cover bg-center aspect-[5/8] bg-[url('/images/mobile/image-graphic-design.jpg')] md:aspect-[6/5] md:bg-[url('/images/desktop/image-graphic-design.jpg')]"
      >
        <!-- <img
          src="/images/desktop/image-graphic-design.jpg"
          alt=""
          class="w-full h-auto"
        /> -->
        <div
          class="flex flex-col items-center justify-center translate-y-20 h-full px-8 text-center"
        >
          <p class="font-fraunces font-black text-2xl text-[hsl(167,40%,24%)]">
            Graphic Design
          </p>
          <p
            class="font-barlow font-semibold text-[hsl(167,40%,24%)] px-6 md:px-16 max-w-xl text-[18px]"
          >
            Greate design make you memorable.We deliver artwork that underscores
            your brand message and captures potential clients'attention.
          </p>
        </div>
      </div>
      <div
        class="relative w-full bg-cover bg-center aspect-[5/8] bg-[url('/images/mobile/image-photography.jpg')] md:aspect-[6/5] md:bg-[url('/images/desktop/image-photography.jpg')]"
      >
        <!-- <img
          src="/images/desktop/image-photography.jpg"
          alt=""
          class="w-full h-auto"
        /> -->
        <div
          class="flex flex-col items-center justify-center translate-y-20 h-full px-8 text-center"
        >
          <p class="font-fraunces font-black text-2xl text-[hsl(167,40%,24%)]">
            Photography
          </p>
          <p
            class="font-barlow font-semibold text-[hsl(167,40%,24%)] px-6 md:px-16 max-w-xl text-[18px]"
          >
            Increase your credibility by getting the most stunning,high-quality
            photos that improve your business image.
          </p>
        </div>
      </div>
    </div>
  </div>
</template>
