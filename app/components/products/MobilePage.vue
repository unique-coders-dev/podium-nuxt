<script setup lang="ts">
import emblaCarouselVue from "embla-carousel-vue";

const { t, locale, localePath } = useLocale();
const p = computed(() => t.value.productsPage);

const filterOpen = ref(false);
const sortOpen = ref(false);

const openFilter = () => {
  filterOpen.value = true;
  document.body.style.overflow = "hidden";
};
const closeFilter = () => {
  filterOpen.value = false;
  document.body.style.overflow = "";
};

const openSort = () => {
  sortOpen.value = true;
  document.body.style.overflow = "hidden";
};
const closeSort = () => {
  sortOpen.value = false;
  document.body.style.overflow = "";
};

onBeforeUnmount(() => {
  document.body.style.overflow = "";
});

const labels = computed(() =>
  locale.value === "ar"
    ? {
        title: "فساتين للنساء",
        results: "نتائج",
        shopByBrand: "تسوق حسب الماركة",
        suggested: "مقترحة لك",
        filter: "فلتر",
        sortBy: "ترتيب حسب",
        sort: "ترتيب",
        sortOptions: [
          "الموصى به",
          "الأحدث",
          "أعلى خصم",
          "أقل سعر",
          "أعلى سعر",
        ],
        apply: "تطبيق",
      }
    : {
        title: "Women Dresses",
        results: "Results",
        shopByBrand: "Shop by Brand",
        suggested: "Suggested for you",
        filter: "Filter",
        sortBy: "Sort by",
        sort: "Sort",
        sortOptions: [
          "Recommended",
          "Newest",
          "Highest Discount",
          "Lowest Price",
          "Highest Price",
        ],
        apply: "Apply",
      },
);

const selectedSort = ref(0);

// Brand carousel using br1-br4 images
const brandImages = ["br1.png", "br2.png", "br3.png", "br4.png"];
const brands = Array.from({ length: 8 }, (_, i) => ({
  id: i + 1,
  image: `/images/${brandImages[i % 4]}`,
  slug: `brand-${(i % 4) + 1}`,
}));

const [emblaRef] = emblaCarouselVue({
  direction: locale.value === "ar" ? "rtl" : "ltr",
  align: "start",
  dragFree: true,
  containScroll: "trimSnaps",
});

// Mock products for suggested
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
];

const products = computed(() =>
  Array.from({ length: 12 }, (_, i) => ({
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
  })),
);
</script>

<template>
  <div class="lg:hidden bg-white min-h-screen">
    <!-- Title with results count -->
    <div class="px-4 pt-4">
      <h1 class="m-0 text-[16px] font-bold text-[#091019]">
        {{ labels.title }} -
        <span class="text-[#EF7E20] font-normal text-[13px]"
          >24,094 {{ labels.results }}</span
        >
      </h1>
    </div>

    <!-- Shop by Brand -->
    <div class="mt-4">
      <h2 class="m-0 text-[16px] font-bold text-[#091019] mb-4 px-4">
        {{ labels.shopByBrand }}
      </h2>
      <div ref="emblaRef" class="overflow-hidden px-4">
        <div class="flex gap-3">
          <NuxtLink
            v-for="brand in brands"
            :key="brand.id"
            :to="localePath('/products')"
            class="flex-none"
          >
            <img
              :src="brand.image"
              alt="Brand"
              class="w-[160px] h-[250px] object-cover"
              loading="lazy"
            />
          </NuxtLink>
        </div>
      </div>
    </div>

    <!-- Suggested -->
    <div class="mt-6 px-4">
      <h2 class="m-0 text-[16px] font-bold text-[#091019] mb-4">
        {{ labels.suggested }}
      </h2>
      <div class="grid grid-cols-2 gap-3 justify-items-center">
        <HomeProductCard
          v-for="product in products"
          :key="product.id"
          :product="product"
          :free-delivery="p.freeDelivery"
          class="!w-[170px]"
        />
      </div>
    </div>

    <!-- Bottom spacer so content isn't hidden by fixed bars -->
    <div class="h-[140px]"></div>

    <!-- Fixed Filter/Sort bar (above MobileBottomNav) -->
    <Teleport to="body">
      <div
        class="lg:hidden fixed bottom-[80px] left-1/2 -translate-x-1/2 z-40 w-[245px] h-[35px] bg-[#091019] text-white flex items-center justify-around rounded-[6px] shadow-[0_4px_20px_rgba(0,0,0,0.15)]"
      >
        <button
          type="button"
          class="flex items-center justify-center px-2 hover:opacity-80 transition-opacity"
          aria-label="Share"
        >
          <i class="ri-share-forward-line text-[16px]"></i>
        </button>
        <div class="w-px h-4 bg-white/30"></div>
        <button
          type="button"
          class="flex items-center gap-1.5 px-2 hover:opacity-80 transition-opacity"
          @click="openFilter"
        >
          <span class="text-[12px]">{{ labels.filter }}</span>
          <i class="ri-equalizer-line text-[14px]"></i>
        </button>
        <div class="w-px h-4 bg-white/30"></div>
        <button
          type="button"
          class="flex items-center gap-1.5 px-2 hover:opacity-80 transition-opacity"
          @click="openSort"
        >
          <span class="text-[12px]">{{ labels.sortBy }}</span>
          <i class="ri-arrow-down-s-line text-[14px]"></i>
        </button>
      </div>
    </Teleport>

    <!-- Sort drawer (bottom sheet) -->
    <Teleport to="body">
      <Transition
        enter-active-class="transition-opacity duration-200"
        enter-from-class="opacity-0"
        enter-to-class="opacity-100"
        leave-active-class="transition-opacity duration-150"
        leave-from-class="opacity-100"
        leave-to-class="opacity-0"
      >
        <div
          v-if="sortOpen"
          class="lg:hidden fixed inset-0 z-[500] bg-black/40"
          @click="closeSort"
        />
      </Transition>

      <Transition
        enter-active-class="transition-transform duration-300 ease-out"
        enter-from-class="translate-y-full"
        enter-to-class="translate-y-0"
        leave-active-class="transition-transform duration-200 ease-in"
        leave-from-class="translate-y-0"
        leave-to-class="translate-y-full"
      >
        <div
          v-if="sortOpen"
          class="lg:hidden fixed bottom-0 inset-x-0 z-[510] bg-white rounded-t-[16px] flex flex-col h-[417px]"
        >
          <!-- Header: title at start, close button at end -->
          <div
            class="flex items-center justify-between px-4 py-4 border-b border-[#E8E8E8] shrink-0"
          >
            <span class="text-[18px] font-medium text-[#091019]">{{
              labels.sort
            }}</span>
            <button
              type="button"
              class="w-9 h-9 rounded-full bg-[#F6F6F6] flex items-center justify-center text-[#091019]"
              @click="closeSort"
            >
              <i class="ri-close-line text-[20px]"></i>
            </button>
          </div>

          <!-- Options -->
          <div class="flex-1 overflow-y-auto">
            <label
              v-for="(option, i) in labels.sortOptions"
              :key="option"
              class="flex items-center justify-between gap-3 px-4 py-4 border-b border-[#E8E8E8] cursor-pointer"
            >
              <span class="text-[14px] text-[#091019]">{{ option }}</span>
              <input
                type="radio"
                :checked="selectedSort === i"
                class="sort-radio"
                @change="selectedSort = i"
              />
            </label>
          </div>
        </div>
      </Transition>
    </Teleport>

    <!-- Filter drawer (from start side) -->
    <Teleport to="body">
      <transition
        enter-active-class="transition-opacity ease-out duration-200"
        enter-from-class="opacity-0"
        enter-to-class="opacity-100"
        leave-active-class="transition-opacity ease-in duration-150"
        leave-from-class="opacity-100"
        leave-to-class="opacity-0"
      >
        <div
          v-if="filterOpen"
          class="lg:hidden fixed inset-0 bg-black/40 z-[500]"
          @click="closeFilter"
        />
      </transition>

      <transition
        enter-active-class="transition-transform ease-out duration-300"
        :enter-from-class="
          locale === 'ar' ? 'translate-x-full' : '-translate-x-full'
        "
        enter-to-class="translate-x-0"
        leave-active-class="transition-transform ease-in duration-200"
        leave-from-class="translate-x-0"
        :leave-to-class="
          locale === 'ar' ? 'translate-x-full' : '-translate-x-full'
        "
      >
        <div
          v-if="filterOpen"
          class="lg:hidden fixed top-0 bottom-0 w-[372px] max-w-[calc(100vw-3rem)] bg-[#F8F8F8] z-[510] flex flex-col"
          :class="locale === 'ar' ? 'right-0' : 'left-0'"
        >
          <div
            class="bg-[#F8F8F8] px-4 py-3 flex items-center justify-between border-b border-[#E5E5E5] shrink-0"
          >
            <h2 class="text-[18px] font-bold text-[#10161E]">
              {{ p.allFilters }}
            </h2>
            <button
              type="button"
              class="w-8 h-8 flex items-center justify-center rounded-full hover:bg-[#E5E5E5] transition-colors"
              @click="closeFilter"
            >
              <i class="ri-close-line text-[20px] text-[#10161E]" />
            </button>
          </div>
          <div class="p-4 flex-1 overflow-y-auto">
            <ProductsFilterSidebar :hide-header="true" />
          </div>
          <!-- Apply button fixed at bottom -->
          <div
            class="shrink-0 bg-[#F8F8F8] border-t border-[#E5E5E5] px-4 py-3"
          >
            <button
              type="button"
              class="w-full h-12 bg-[#EF7E20] text-white text-[14px] font-medium rounded-[8px] hover:bg-[#D66915] transition-colors"
              @click="closeFilter"
            >
              {{ labels.apply }}
            </button>
          </div>
        </div>
      </transition>
    </Teleport>
  </div>
</template>

<style scoped>
input[type="radio"].sort-radio {
  appearance: none;
  -webkit-appearance: none;
  width: 22px;
  height: 22px;
  border: 1.5px solid #d5d5d5;
  border-radius: 50%;
  background-color: #fff;
  cursor: pointer;
  position: relative;
  flex-shrink: 0;
  transition: border-color 0.15s;
}

input[type="radio"].sort-radio:checked {
  border-color: #ef7e20;
}

input[type="radio"].sort-radio:checked::after {
  content: "";
  position: absolute;
  top: 50%;
  left: 50%;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background-color: #ef7e20;
  transform: translate(-50%, -50%);
}
</style>
