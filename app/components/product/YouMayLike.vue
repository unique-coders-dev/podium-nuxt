<script setup lang="ts">
import emblaCarouselVue from "embla-carousel-vue";

const { t, locale, localePath } = useLocale();
const p = computed(() => t.value.productPage);
const products = computed(() => t.value.productsWinterJackets.items);

const ROWS = 2;
const productColumns = computed(() => {
  const cols: (typeof products.value)[] = [];
  for (let i = 0; i < products.value.length; i += ROWS) {
    cols.push(products.value.slice(i, i + ROWS));
  }
  return cols;
});

const [emblaRef, emblaApi] = emblaCarouselVue({
  loop: false,
  align: "start",
  direction: locale.value === "ar" ? "rtl" : "ltr",
});

const goVisualLeft = () =>
  locale.value === "ar"
    ? emblaApi.value?.scrollNext()
    : emblaApi.value?.scrollPrev();

const goVisualRight = () =>
  locale.value === "ar"
    ? emblaApi.value?.scrollPrev()
    : emblaApi.value?.scrollNext();
</script>

<template>
  <section class="mt-10 lg:mt-12">
    <!-- Divider -->
    <div class="h-[1px] bg-[#CECECE] w-full mb-8"></div>

    <!-- Header -->
    <div class="flex items-center justify-between mb-5">
      <h2 class="m-0 text-[18px] lg:text-[20px] font-bold text-[#10161E]">
        {{ p.youMayLikeTitle }}
      </h2>
      <NuxtLink
        :to="localePath('/products')"
        class="text-[14px] font-semibold text-[#EF7E20] border border-[#EF7E20] rounded-none px-4 py-1.5 hover:opacity-80 transition-opacity"
      >
        {{ p.youMayLikeViewAll }}
      </NuxtLink>
    </div>

    <!-- Carousel -->
    <div class="relative">
      <div ref="emblaRef" class="overflow-hidden">
        <div class="flex">
          <div
            v-for="(col, idx) in productColumns"
            :key="idx"
            class="shrink-0 grow-0 basis-[157px] sm:basis-[46%] md:basis-[32%] lg:basis-[25%] xl:basis-[19.23%] pe-3 sm:pe-4"
          >
            <div class="flex flex-col gap-3 sm:gap-5">
              <HomeProductCard
                v-for="product in col"
                :key="product.id"
                :product="product"
                :free-delivery="t.products.freeDelivery"
              />
            </div>
          </div>
        </div>
      </div>

      <button
        type="button"
        aria-label="Previous"
        class="absolute top-1/2 -translate-y-1/2 left-1 lg:-left-14 w-7 h-7 lg:w-12 lg:h-12 rounded-full bg-[#F8F8F8] flex items-center justify-center hover:opacity-90 transition-opacity shadow-[0_2px_8px_rgba(0,0,0,0.08)]"
        @click="goVisualLeft"
      >
        <i class="ri-arrow-left-s-line text-base lg:text-2xl text-[#1A1A1A]" />
      </button>
      <button
        type="button"
        aria-label="Next"
        class="absolute top-1/2 -translate-y-1/2 right-1 lg:-right-14 w-7 h-7 lg:w-12 lg:h-12 rounded-full bg-[#F8F8F8] flex items-center justify-center hover:opacity-90 transition-opacity shadow-[0_2px_8px_rgba(0,0,0,0.08)]"
        @click="goVisualRight"
      >
        <i class="ri-arrow-right-s-line text-base lg:text-2xl text-[#1A1A1A]" />
      </button>
    </div>
  </section>
</template>
