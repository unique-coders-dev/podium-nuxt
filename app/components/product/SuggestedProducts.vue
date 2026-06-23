<script setup lang="ts">
const { t } = useLocale();
const p = computed(() => t.value.productPage);
const g = computed(() => t.value.productsGrid);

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
    id: 2000 + i,
    image: baseImages[i % baseImages.length]!,
    brand: g.value.brand,
    name: g.value.name,
    price: 95,
    originalPrice: 135,
    discount: 30,
    currency: g.value.currency,
    rating: 5,
    reviews: 2,
    colors: 2,
    cashback: g.value.cashback,
  }))
);

const visibleCount = ref(COLS * INITIAL_ROWS);
const visibleProducts = computed(() => allProducts.value.slice(0, visibleCount.value));
const hasMore = computed(() => visibleCount.value < allProducts.value.length);

const loadMore = () => {
  visibleCount.value = Math.min(
    visibleCount.value + COLS * ROWS_PER_LOAD,
    allProducts.value.length
  );
};
</script>

<template>
  <section class="mt-10 lg:mt-12">
    <!-- Divider -->
    <div class="h-[1px] bg-[#CECECE] w-full mb-8"></div>

    <!-- Title -->
    <h2 class="text-[18px] lg:text-[20px] font-bold text-[#10161E] mb-5">
      {{ p.suggestedTitle }}
    </h2>

    <!-- Grid -->
    <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-4">
      <HomeProductCard
        v-for="product in visibleProducts"
        :key="product.id"
        :product="product"
        :free-delivery="t.products.freeDelivery"
      />
    </div>

    <!-- Load More -->
    <div class="mt-8 flex justify-center">
      <button
        v-if="hasMore"
        type="button"
        class="flex items-center gap-1 text-[14px] font-medium text-[#10161E] hover:opacity-80 transition-opacity"
        @click="loadMore"
      >
        <span>{{ g.loadMore }}</span>
        <i class="ri-arrow-down-s-line text-[18px]" />
      </button>
      <p v-else class="text-[14px] text-[#686F77]">
        {{ g.noMore }}
      </p>
    </div>
  </section>
</template>
