<script setup lang="ts">
import emblaCarouselVue from "embla-carousel-vue";

const { t, locale, localePath } = useLocale();

const [emblaRef] = emblaCarouselVue({
  loop: false,
  align: "start",
  direction: locale.value === "ar" ? "rtl" : "ltr",
  containScroll: "trimSnaps",
});
</script>

<template>
  <section class="mt-10">
    <div class="max-w-[1536px] mx-auto px-3 sm:px-6 lg:px-10">
      <div class="flex items-center justify-between mb-4 px-1 sm:px-0">
        <h2 class="text-[18px] font-semibold text-[#10161E]">
          {{ t.brands.title }}
        </h2>
      </div>

      <!-- Mobile carousel -->
      <div class="sm:hidden">
        <div ref="emblaRef" class="overflow-hidden">
          <div class="flex">
            <NuxtLink
              v-for="b in t.brands.items"
              :key="b.id"
              :to="localePath('/products')"
              class="shrink-0 grow-0 basis-[212px] pe-3 block"
            >
              <div class="bg-white rounded-[8px] overflow-hidden w-[200px]">
                <div class="h-[200px] flex items-center justify-center bg-white">
                  <img
                    :src="b.image"
                    :alt="b.name"
                    class="w-full h-full object-cover"
                  />
                </div>
                <div
                  class="py-2 text-center text-white text-[18px] font-bold"
                  style="background: #ef7e20"
                >
                  {{ b.name }}
                </div>
              </div>
            </NuxtLink>
          </div>
        </div>
      </div>

      <!-- Desktop grid -->
      <div class="hidden sm:grid sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <NuxtLink
          v-for="b in t.brands.items"
          :key="b.id"
          :to="localePath('/products')"
          class="block bg-white rounded-[8px] overflow-hidden hover:opacity-95 transition-opacity"
        >
          <div class="h-[200px] sm:h-[250px] lg:h-[290px] flex items-center justify-center bg-white">
            <img
              :src="b.image"
              :alt="b.name"
              class="w-full h-full object-cover"
            />
          </div>
          <div
            class="py-2 text-center text-white text-[18px] font-bold"
            style="background: #ef7e20"
          >
            {{ b.name }}
          </div>
        </NuxtLink>
      </div>
    </div>
  </section>
</template>
