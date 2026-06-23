<script setup lang="ts">
const { t, locale, localePath } = useLocale(); // localePath used for brand links
const p = computed(() => t.value.productsPage);

// Sort dropdown
const sortOpen = ref(false);
const sortOptions = computed(() => [p.value.recommended, p.value.sortNewest, p.value.sortPriceLow, p.value.sortPriceHigh]);
const selectedSort = ref(0);
const sortRef = ref<HTMLElement | null>(null);
const toggleSort = () => { sortOpen.value = !sortOpen.value; };
const selectSort = (i: number) => { selectedSort.value = i; sortOpen.value = false; };

const handleDocClick = (e: MouseEvent) => {
  if (sortRef.value && !sortRef.value.contains(e.target as Node)) {
    sortOpen.value = false;
  }
};
onMounted(() => document.addEventListener('click', handleDocClick));
onBeforeUnmount(() => document.removeEventListener('click', handleDocClick));

// Active tags
const activeTags = ref([...p.value.activeTags]);
const removeTag = (tag: string) => { activeTags.value = activeTags.value.filter(t => t !== tag); };

// Brand logos for the page
const pageBrands = [
  { image: '/images/brand1.jpg', name: 'DG', path: '/brands/dg', dark: false },
  { image: '/images/brand6.jpg', name: 'FILA', path: '/brands/fila', dark: false },
  { image: '/images/brand8.png', name: 'elegante', path: '/brands/elegante', dark: false },
  { image: '/images/brand7.png', name: 'PUMA', path: '/brands/puma', dark: false },
  { image: '/images/brand5.png', name: 'NIKE', path: '/brands/nike', dark: false },
  { image: '/images/brand2.jpg', name: 'Adidas', path: '/brands/adidas', dark: true },
];

// Products (same reuse pattern as ProductsGrid)
const baseImages = [
  '/images/p1.png', '/images/p2.png', '/images/p3.jpg', '/images/p4.png',
  '/images/p5.png', '/images/p6.png', '/images/p7.jpg', '/images/p8.jpg',
  '/images/p9.jpg', '/images/p10.jpg', '/images/p11.jpg', '/images/p12.jpg',
  '/images/p13.jpg', '/images/p14.jpg', '/images/p15.jpg', '/images/p16.jpg',
  '/images/p17.jpg',
];

const TOTAL = 35;
const INITIAL = 16;
const PER_LOAD = 8;

const allProducts = computed(() =>
  Array.from({ length: TOTAL }, (_, i) => ({
    id: 2000 + i,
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

const visibleCount = ref(INITIAL);
const visibleProducts = computed(() => allProducts.value.slice(0, visibleCount.value));
const hasMore = computed(() => visibleCount.value < TOTAL);
const loadMore = () => { visibleCount.value = Math.min(visibleCount.value + PER_LOAD, TOTAL); };
</script>

<template>
  <div class="flex-1 min-w-0">
    <!-- Sort bar -->
    <div class="flex items-center justify-between mb-5 h-[24px]">
      <span class="text-[14px] text-[#10161E]">
        {{ p.showingLabel }} {{ p.totalResults }} {{ p.resultsLabel }}
      </span>

      <div ref="sortRef" class="relative flex items-center gap-2">
        <span class="text-[14px] text-[#686F77]">{{ p.sortBy }}</span>
        <button
          type="button"
          class="flex items-center gap-1 text-[14px] text-[#10161E] font-medium"
          @click="toggleSort"
        >
          <span>{{ sortOptions[selectedSort] }}</span>
          <i
            class="ri-arrow-down-s-line text-[16px] transition-transform"
            :class="{ 'rotate-180': sortOpen }"
          />
        </button>

        <transition
          enter-active-class="transition ease-out duration-150"
          enter-from-class="opacity-0 -translate-y-1"
          enter-to-class="opacity-100 translate-y-0"
          leave-active-class="transition ease-in duration-100"
          leave-from-class="opacity-100 translate-y-0"
          leave-to-class="opacity-0 -translate-y-1"
        >
          <div
            v-if="sortOpen"
            class="absolute top-full mt-2 bg-white border border-[#E5E5E5] rounded-[8px] shadow-[0_4px_16px_rgba(0,0,0,0.1)] z-30 min-w-[180px]"
            :class="locale === 'ar' ? 'left-0' : 'right-0'"
          >
            <button
              v-for="(opt, i) in sortOptions"
              :key="opt"
              type="button"
              class="w-full text-start px-4 py-2.5 text-[13px] hover:bg-[#F8F8F8] transition-colors"
              :class="selectedSort === i ? 'text-[#EF7E20] font-medium' : 'text-[#10161E]'"
              @click="selectSort(i)"
            >
              {{ opt }}
            </button>
          </div>
        </transition>
      </div>
    </div>

    <!-- Active filter tags -->
    <div v-if="activeTags.length" class="flex flex-wrap gap-2 mb-4">
      <span
        v-for="tag in activeTags"
        :key="tag"
        class="inline-flex items-center gap-1.5 px-3 py-1 bg-white border border-[#E5E5E5] rounded-full text-[13px] text-[#10161E]"
      >
        {{ tag }}
        <button
          type="button"
          class="w-4 h-4 flex items-center justify-center rounded-full hover:bg-[#F0F0F0] transition-colors"
          @click="removeTag(tag)"
        >
          <i class="ri-close-line text-[12px]" />
        </button>
      </span>
    </div>

    <!-- Brand logos row -->
    <div class="flex gap-3 mb-6 overflow-x-auto pb-1">
      <NuxtLink
        v-for="brand in pageBrands"
        :key="brand.name"
        :to="localePath(brand.path)"
        class="shrink-0 flex items-center justify-center rounded-[16px] overflow-hidden border border-[#E8E8E8] hover:shadow-md transition-shadow"
        :class="brand.dark ? 'bg-[#1A1A1A]' : 'bg-white'"
        style="width: 165px; height: 160px;"
      >
        <img
          :src="brand.image"
          :alt="brand.name"
          class="max-w-full max-h-full object-contain p-3"
        />
      </NuxtLink>
    </div>

    <!-- Product grid -->
    <div class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-4">
      <HomeProductCard
        v-for="product in visibleProducts"
        :key="product.id"
        :product="product"
        :free-delivery="p.freeDelivery"
      />
    </div>

    <!-- See more -->
    <div class="mt-8 flex justify-center">
      <button
        v-if="hasMore"
        type="button"
        class="flex items-center gap-1.5 text-[14px] font-medium text-[#10161E] hover:opacity-80 transition-opacity"
        @click="loadMore"
      >
        <span>{{ p.seeMore }}</span>
        <i class="ri-arrow-down-s-line text-[18px]" />
      </button>
      <p v-else class="text-[14px] text-[#686F77]">{{ p.noMore }}</p>
    </div>
  </div>
</template>
