<script setup lang="ts">
import emblaCarouselVue from "embla-carousel-vue";

const { locale, localePath } = useLocale();

type Product = {
  id: number;
  image: string;
  brand: string;
  name: string;
  price: number;
  originalPrice: number;
  discount: number;
  currency: string;
  rating: number;
  reviews: number;
  colors: number;
  cashback: string;
};

const props = withDefaults(
  defineProps<{
    section: { title: string; viewAll: string; path: string };
    products: readonly Product[];
    freeDelivery: string;
    rows?: number;
  }>(),
  { rows: 1 }
);

const productColumns = computed<Product[][]>(() => {
  const r = Math.max(1, props.rows);
  const cols: Product[][] = [];
  for (let i = 0; i < props.products.length; i += r) {
    cols.push(props.products.slice(i, i + r) as Product[]);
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
  <section class="mt-10">
    <div class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10">
      <div class="flex items-center justify-between mb-4">
        <h2 class="text-[18px] font-semibold text-[#10161E]">
          {{ section.title }}
        </h2>
        <NuxtLink
          :to="localePath('/products')"
          class="text-[14px] font-medium text-[#10161E] hover:opacity-80"
        >
          {{ section.viewAll }}
        </NuxtLink>
      </div>

      <div class="relative">
        <div ref="emblaRef" class="overflow-hidden">
          <div class="flex">
            <div
              v-for="(col, idx) in productColumns"
              :key="idx"
              class="shrink-0 grow-0 basis-[157px] sm:basis-[46%] md:basis-[32%] lg:basis-[25%] xl:basis-[19.23%] pe-3 sm:pe-4"
            >
              <div class="flex flex-col gap-5">
                <HomeProductCard
                  v-for="p in col"
                  :key="p.id"
                  :product="p"
                  :free-delivery="freeDelivery"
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
    </div>
  </section>
</template>
