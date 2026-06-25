<script setup lang="ts">
const { locale, localePath } = useLocale();

const strings = computed(() =>
  locale.value === "ar"
    ? {
        shopByCategory: "تسوق حسب الفئة",
        shopByBrand: "تسوقوا حسب الماركة",
        sidebar: [
          "ملابس",
          "أحذية",
          "إكسسوارات",
          "حقائب",
          "العلامات التجارية",
          "رياضة",
          "وصل حديثاً",
          "مميز",
          "تخفيضات",
        ],
        items: [
          "تيشيرتات",
          "بلايز",
          "فساتين",
          "هوديات",
          "جاكيتات",
          "بناطيل",
          "تيشيرتات",
          "بلايز",
          "فساتين",
          "هوديات",
          "جاكيتات",
          "بناطيل",
        ],
      }
    : {
        shopByCategory: "Shop by Category",
        shopByBrand: "Shop by Brand",
        sidebar: [
          "Clothing",
          "Shoes",
          "Accessories",
          "Bags",
          "Brands",
          "Sports",
          "New Arrivals",
          "Featured",
          "Sale",
        ],
        items: [
          "T-shirts",
          "Blouses",
          "Dresses",
          "Hoodies",
          "Jackets",
          "Pants",
          "T-shirts",
          "Blouses",
          "Dresses",
          "Hoodies",
          "Jackets",
          "Pants",
        ],
      },
);

const categoryImages = [
  "/images/p1.png",
  "/images/p3.jpg",
  "/images/p4.png",
  "/images/p2.png",
  "/images/p5.png",
  "/images/p6.png",
  "/images/p1.png",
  "/images/p3.jpg",
  "/images/p4.png",
  "/images/p2.png",
  "/images/p5.png",
  "/images/p6.png",
];

const brandImages = [
  "/images/brand1.jpg",
  "/images/brand2.jpg",
  "/images/brand5.png",
  "/images/brand6.jpg",
  "/images/brand7.png",
  "/images/brand8.png",
  "/images/brand1.jpg",
  "/images/brand2.jpg",
  "/images/brand5.png",
];

const activeSidebar = ref(0);

const hideTopBar = useState<boolean>("hideTopBar", () => false);
const mainTop = computed(() => (hideTopBar.value ? "87px" : "131px"));
</script>

<template>
  <main
    class="fixed inset-x-0 bottom-[62px] z-[1] bg-white overflow-hidden transition-[top] duration-300 ease-in-out"
    :style="{ top: mainTop }"
  >
    <div class="flex items-stretch h-full">
      <!-- Sidebar (start side: right in RTL, left in LTR) — fixed, no scroll -->
      <aside class="w-[105px] shrink-0 bg-white h-full overflow-y-auto">
        <ul class="flex flex-col">
          <li v-for="(name, idx) in strings.sidebar" :key="idx">
            <button
              type="button"
              class="w-full py-3 px-3 text-start text-[16px] transition-colors"
              :class="
                idx === activeSidebar
                  ? 'bg-[#EF7E20] text-white'
                  : 'text-[#10161E] hover:bg-[#F8F8F8]'
              "
              @click="activeSidebar = idx"
            >
              {{ name }}
            </button>
          </li>
        </ul>
      </aside>

      <!-- Main content — scrolls independently with extra bottom breathing room -->
      <div class="flex-1 min-w-0 h-full overflow-y-auto px-3 pt-3 pb-8">
        <!-- Shop by Category -->
        <h2 class="text-[14px] text-black text-end mb-3">
          {{ strings.shopByCategory }}
        </h2>
        <div class="grid grid-cols-3 gap-x-2 gap-y-3">
          <NuxtLink
            v-for="(name, idx) in strings.items"
            :key="`cat-${idx}`"
            :to="localePath('/products')"
            class="flex flex-col items-center hover:opacity-90 transition-opacity"
          >
            <div
              class="w-[80px] h-[70px] overflow-hidden rounded-[4px] bg-[#EAEAEA]"
            >
              <img
                :src="categoryImages[idx % categoryImages.length]"
                :alt="name"
                class="w-full h-full object-cover"
              />
            </div>
            <p class="mt-1 text-[10px] text-[#10161E] text-center">
              {{ name }}
            </p>
          </NuxtLink>
        </div>

        <!-- Shop by Brand -->
        <h2 class="text-[14px] text-black text-end mt-5 mb-3">
          {{ strings.shopByBrand }}
        </h2>
        <div class="grid grid-cols-3 gap-x-2 gap-y-3">
          <NuxtLink
            v-for="(img, idx) in brandImages"
            :key="`brand-${idx}`"
            :to="localePath('/products')"
            class="w-[80px] h-[70px] overflow-hidden rounded-[4px] bg-[#EAEAEA] flex items-center justify-center mx-auto hover:opacity-90 transition-opacity"
          >
            <img
              :src="img"
              alt=""
              class="max-w-full max-h-full object-contain p-2"
            />
          </NuxtLink>
        </div>
      </div>
    </div>
  </main>
</template>
