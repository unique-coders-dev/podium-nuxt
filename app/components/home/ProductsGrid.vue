<script setup lang="ts">
import emblaCarouselVue from "embla-carousel-vue";

const { t, locale } = useLocale();

const COLS = 5;
const INITIAL_ROWS = 3;
const ROWS_PER_LOAD = 2;
const TOTAL_PRODUCTS = 35;

const baseImages = [
  "/images/p1.png",
  "/images/p2.png",
  "/images/p3.jpg",
  "/images/p4.png",
  "/images/p5.png",
  "/images/p6.png",
  "/images/p7.jpg",
  "/images/p8.jpg",
  "/images/p9.jpg",
  "/images/p10.jpg",
  "/images/p11.jpg",
  "/images/p12.jpg",
  "/images/p13.jpg",
  "/images/p14.jpg",
  "/images/p15.jpg",
  "/images/p16.jpg",
  "/images/p17.jpg",
];

const allProducts = computed(() =>
  Array.from({ length: TOTAL_PRODUCTS }, (_, i) => ({
    id: 1000 + i,
    image: baseImages[i % baseImages.length]!,
    brand: t.value.productsGrid.brand,
    name: t.value.productsGrid.name,
    price: 95,
    originalPrice: 135,
    discount: 30,
    currency: t.value.productsGrid.currency,
    rating: 5,
    reviews: 2,
    colors: 2,
    cashback: t.value.productsGrid.cashback,
  }))
);

const visibleCount = ref(COLS * INITIAL_ROWS);

const visibleProducts = computed(() =>
  allProducts.value.slice(0, visibleCount.value)
);

const hasMore = computed(
  () => visibleCount.value < allProducts.value.length
);

const loadMore = () => {
  visibleCount.value = Math.min(
    visibleCount.value + COLS * ROWS_PER_LOAD,
    allProducts.value.length
  );
};

// Mobile: chunk products into 2-row columns for the carousel
const mobileColumns = computed(() => {
  const cols: typeof allProducts.value[] = [];
  for (let i = 0; i < allProducts.value.length; i += 2) {
    cols.push(allProducts.value.slice(i, i + 2));
  }
  return cols;
});

const [emblaRef] = emblaCarouselVue({
  loop: false,
  align: "start",
  direction: locale.value === "ar" ? "rtl" : "ltr",
  containScroll: "trimSnaps",
});
</script>

<template>
  <section class="mt-3 sm:mt-10">
    <div class="max-w-[1536px] mx-auto px-3 sm:px-6 lg:px-10">
      <h2 class="text-[18px] font-semibold text-[#10161E] mb-4 px-1 sm:px-0">
        {{ t.productsGrid.title }}
      </h2>

      <!-- Mobile: 2-row horizontal carousel -->
      <div class="sm:hidden">
        <div ref="emblaRef" class="overflow-hidden">
          <div class="flex">
            <div
              v-for="(col, idx) in mobileColumns"
              :key="idx"
              class="shrink-0 grow-0 basis-[157px] pe-3"
            >
              <div class="flex flex-col gap-3">
                <HomeProductCard
                  v-for="p in col"
                  :key="p.id"
                  :product="p"
                  :free-delivery="t.products.freeDelivery"
                />
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Desktop grid + see-more -->
      <div class="hidden sm:block">
        <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-3 sm:gap-4 justify-items-center sm:justify-items-stretch">
          <HomeProductCard
            v-for="p in visibleProducts"
            :key="p.id"
            :product="p"
            :free-delivery="t.products.freeDelivery"
          />
        </div>

        <div class="mt-8 flex justify-center">
          <button
            v-if="hasMore"
            type="button"
            class="flex items-center gap-1 text-[14px] font-medium text-[#10161E] hover:opacity-80 transition-opacity"
            @click="loadMore"
          >
            <span>{{ t.productsGrid.loadMore }}</span>
            <i class="ri-arrow-down-s-line text-[18px]" />
          </button>
          <p v-else class="text-[14px] text-[#686F77]">
            {{ t.productsGrid.noMore }}
          </p>
        </div>
      </div>
    </div>
  </section>
</template>
