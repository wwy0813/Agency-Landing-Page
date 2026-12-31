<template>
  <div>
    <div class="grid grid-cols-1 md:grid-cols-2">
      <div
        class="flex flex-col items-center justify-center h-full gap-8 px-20 py-20"
      >
        <div
          class="w-full max-w-xl text-center flex flex-col gap-8 md:text-left"
        >
          <h2 class="font-fraunces font-black text-3xl">
            Transform your brand
          </h2>
          <p
            class="inline-block font-barlow font-semibold text-[hsl(213,9%,39%)] md:max-w-xl text-[18px]"
          >
            We are a full-service creative agency specializing in helping brands
            grow fast. Engage your client through compelling visuals that do
            most of the marketing for you.
          </p>
          <a
            href="#"
            class="relative self-center md:self-start inline-block isolate font-fraunces font-bold text-[18px] after:content-[''] after:absolute after:left-0 after:bottom-0 after:h-[40%] after:w-full md:after:w-0 after:rounded-full after:bg-[hsl(51,100%,49%)] after:-z-10 after:transition-all after:duration-300 hover:after:w-full"
          >
            LEARN MORE
          </a>
          <!-- <p class="font-fraunces font-bold text-[18px]">LEARN MORE</p> -->
        </div>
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
        class="flex flex-col items-center justify-center h-full gap-8 px-20 py-20"
      >
        <div
          class="w-full max-w-xl flex flex-col text-center gap-8 md:text-left"
        >
          <h2 class="font-fraunces font-black text-3xl">
            Stand out to the right audiencce
          </h2>
          <p
            class="inline-block font-barlow font-semibold text-[hsl(213,9%,39%)] md:max-w-xl text-[18px]"
          >
            Using a collaborative formula of designers,researchers,
            photographers, videographers,and copywriters,we'll build and extend
            your build in digital places.
          </p>
          <a
            href="#"
            class="relative self-center md:self-start inline-block isolate font-fraunces font-bold text-[18px] after:content-[''] after:absolute after:left-0 after:bottom-0 after:h-[40%] after:w-full md:after:w-0 after:rounded-full after:bg-[hsl(7,99%,70%)] after:-z-10 after:transition-all after:duration-300 hover:after:w-full"
          >
            LEARN MORE
          </a>
          <!-- <p class="font-fraunces font-bold text-[18px]">LEARN MODE</p> -->
        </div>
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
          class="flex flex-col items-center justify-end pb-20 md:pb-40 h-full px-8 text-center gap-6"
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
          class="flex flex-col items-center justify-end pb-20 md:pb-40 h-full px-8 text-center gap-6"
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
