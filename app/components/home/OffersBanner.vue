<script setup lang="ts">
import emblaCarouselVue from "embla-carousel-vue";

const { t, localePath } = useLocale();

const slides = computed(() => t.value.offers.slides);

const [emblaRef, emblaApi] = emblaCarouselVue({
  loop: true,
  direction: "ltr",
});

const goVisualLeft = () => emblaApi.value?.scrollPrev();
const goVisualRight = () => emblaApi.value?.scrollNext();
</script>

<template>
  <section class="mt-3 lg:mt-14">
    <div class="max-w-[1536px] mx-auto px-3 sm:px-6 lg:px-10">
      <div dir="ltr" class="relative">
        <div
          ref="emblaRef"
          class="overflow-hidden rounded-[4px] lg:rounded-[8px]"
        >
          <div class="flex">
            <NuxtLink
              v-for="slide in slides"
              :key="slide.id"
              :to="localePath('/products')"
              class="shrink-0 grow-0 basis-full h-[41px] lg:h-[165px]"
            >
              <img
                :src="slide.image"
                :alt="slide.alt"
                class="w-full h-full object-cover"
              />
            </NuxtLink>
          </div>
        </div>

        <button
          type="button"
          aria-label="Previous"
          class="hidden lg:flex absolute top-1/2 -translate-y-1/2 left-2 lg:-left-14 w-7 h-7 lg:w-12 lg:h-12 rounded-full bg-[#F8F8F8] items-center justify-center hover:opacity-90 transition-opacity shadow-[0_2px_8px_rgba(0,0,0,0.08)]"
          @click="goVisualLeft"
        >
          <i class="ri-arrow-left-s-line text-base lg:text-2xl text-[#1A1A1A]" />
        </button>

        <button
          type="button"
          aria-label="Next"
          class="hidden lg:flex absolute top-1/2 -translate-y-1/2 right-2 lg:-right-14 w-7 h-7 lg:w-12 lg:h-12 rounded-full bg-[#F8F8F8] items-center justify-center hover:opacity-90 transition-opacity shadow-[0_2px_8px_rgba(0,0,0,0.08)]"
          @click="goVisualRight"
        >
          <i class="ri-arrow-right-s-line text-base lg:text-2xl text-[#1A1A1A]" />
        </button>
      </div>
    </div>
  </section>
</template>
