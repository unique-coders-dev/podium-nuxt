<script setup lang="ts">
const { t, locale, localePath } = useLocale();
const router = useRouter();
const p = computed(() => t.value.productPage);

const images = [
  "/images/p4.png",
  "/images/p2.png",
  "/images/p3.jpg",
  "/images/p1.png",
  "/images/p5.png",
];
const currentImage = ref(0);
const quantity = ref(1);
const selectedSize = ref(p.value.defaultSize);
const selectedColor = ref(p.value.defaultColor);

const nextImage = () => {
  if (currentImage.value < images.length - 1) currentImage.value++;
};
const prevImage = () => {
  if (currentImage.value > 0) currentImage.value--;
};

const shareOpen = ref(false);
const sizeChartOpen = ref(false);
const shareRef = ref<HTMLElement | null>(null);

const handleShareClickOutside = (e: MouseEvent) => {
  if (shareRef.value && !shareRef.value.contains(e.target as Node)) {
    shareOpen.value = false;
  }
};

const isScrolled = ref(false);
const onScroll = () => {
  isScrolled.value = window.scrollY > 40;
};

const hideBottomBar = useState<boolean>("hideBottomBar", () => false);

const isCartDrawerOpen = ref(false);
const openCartDrawer = () => {
  isCartDrawerOpen.value = true;
  document.body.style.overflow = "hidden";
};
const closeCartDrawer = () => {
  isCartDrawerOpen.value = false;
  document.body.style.overflow = "";
};

onMounted(() => {
  document.addEventListener("click", handleShareClickOutside);
  window.addEventListener("scroll", onScroll, { passive: true });
  onScroll();
});
onUnmounted(() => {
  document.removeEventListener("click", handleShareClickOutside);
  window.removeEventListener("scroll", onScroll);
  document.body.style.overflow = "";
});

// Direction-aware arrow icons
const startIcon = computed(() =>
  locale.value === "ar" ? "ri-arrow-right-s-line" : "ri-arrow-left-s-line",
);
const endIcon = computed(() =>
  locale.value === "ar" ? "ri-arrow-left-s-line" : "ri-arrow-right-s-line",
);
</script>

<template>
  <div>
    <!-- Mobile fixed top action bar -->
    <div
      class="lg:hidden fixed top-0 inset-x-0 z-30 px-3 py-3 flex items-center justify-between transition-all duration-200"
      :class="
        isScrolled
          ? 'bg-white/70 backdrop-blur-lg shadow-[0_2px_10px_rgba(0,0,0,0.05)]'
          : 'pointer-events-none'
      "
    >
      <button
        type="button"
        class="pointer-events-auto w-10 h-10 rounded-full bg-white shadow-[0px_4px_20px_0px_#64646426] flex items-center justify-center text-[#091019] hover:bg-gray-50 transition-colors"
        aria-label="Back"
        @click="router.back()"
      >
        <i :class="startIcon" class="text-xl"></i>
      </button>
      <div class="flex items-center gap-2.5 pointer-events-auto">
        <button
          type="button"
          class="w-10 h-10 rounded-full bg-white shadow-[0px_4px_20px_0px_#64646426] flex items-center justify-center text-[#091019] hover:bg-gray-50 transition-colors"
          aria-label="Share"
        >
          <i class="ri-share-line text-lg"></i>
        </button>
        <button
          type="button"
          class="w-10 h-10 rounded-full bg-white shadow-[0px_4px_20px_0px_#64646426] flex items-center justify-center hover:bg-gray-50 transition-colors"
          aria-label="Wishlist"
        >
          <i class="ri-heart-line text-lg text-[#091019]"></i>
        </button>
        <button
          type="button"
          class="w-10 h-10 rounded-full bg-white shadow-[0px_4px_20px_0px_#64646426] flex items-center justify-center text-[#091019] hover:bg-gray-50 transition-colors"
          aria-label="Search"
        >
          <i class="ri-search-line text-lg"></i>
        </button>
      </div>
    </div>

    <!-- Mobile big gallery -->
    <div class="lg:hidden relative h-[550px] bg-gray-100 overflow-hidden">
      <img
        :src="images[currentImage]"
        :alt="p.productTitle"
        class="w-full h-full object-cover"
      />
      <!-- Dots -->
      <div
        class="absolute bottom-4 inset-x-0 flex items-center justify-center gap-1.5 z-10"
      >
        <button
          v-for="(_, i) in images"
          :key="i"
          type="button"
          class="rounded-full transition-all duration-200"
          :class="
            i === currentImage
              ? 'w-4 h-2 bg-[#EF7E20]'
              : 'w-2 h-2 bg-white/70'
          "
          @click="currentImage = i"
        />
      </div>
    </div>

    <div class="hidden lg:block max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10 pt-2">
      <!-- Breadcrumbs -->
      <div class="mb-3 lg:mb-4 flex flex-col items-start">
        <nav class="flex items-center gap-1.5 flex-wrap">
          <template v-for="(crumb, i) in p.breadcrumbs" :key="crumb.label">
            <NuxtLink
              v-if="i < p.breadcrumbs.length - 1"
              :to="localePath(crumb.path)"
              class="text-[14px] text-[#686F77] hover:text-[#10161E] transition-colors"
              >{{ crumb.label }}</NuxtLink
            >
            <span v-else class="text-[14px] text-[#10161E] font-medium">{{
              crumb.label
            }}</span>
            <span
              v-if="i < p.breadcrumbs.length - 1"
              class="text-[14px] text-[#686F77]"
              >/</span
            >
          </template>
        </nav>
      </div>
    </div>

    <div class="bg-white lg:bg-[#F8F8F8]">
      <div class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10">
        <div class="flex flex-col lg:flex-row gap-10 items-start">
          <!-- Image column (desktop only — mobile uses big gallery above) -->
          <div class="hidden lg:block w-full lg:w-[560px] shrink-0">
            <!-- Main Image -->
            <div
              class="relative w-full h-[300px] sm:h-[420px] lg:h-[560px] bg-white border border-[#F0F0F0] rounded-[16px] mb-4"
            >
              <img
                :src="images[currentImage]"
                class="w-full h-full object-contain mix-blend-multiply rounded-[16px]"
              />

              <!-- Badges -->
              <div
                class="absolute top-4 start-4 bg-[#EF7E20] text-white text-[13px] font-bold px-3 py-1 rounded-[24px]"
              >
                <span dir="ltr">{{ p.discountBadge }}</span>
              </div>
              <div
                class="absolute top-4 end-4 bg-[#00AE34] text-white text-[13px] font-bold px-3 py-1 rounded-[24px]"
              >
                {{ p.newArrivalBadge }}
              </div>

              <!-- Arrows -->
              <button
                @click="prevImage"
                class="absolute top-1/2 -translate-y-1/2 start-4 w-[40px] h-[40px] rounded-full bg-white border border-[#E6E6E6] flex items-center justify-center text-[#020514] hover:bg-gray-50 shadow-sm transition-colors"
              >
                <i :class="[startIcon, 'text-[20px]']"></i>
              </button>
              <button
                @click="nextImage"
                class="absolute top-1/2 -translate-y-1/2 end-4 w-[40px] h-[40px] rounded-full bg-white border border-[#E6E6E6] flex items-center justify-center text-[#020514] hover:bg-gray-50 shadow-sm transition-colors"
              >
                <i :class="[endIcon, 'text-[20px]']"></i>
              </button>

              <!-- Dots -->
              <div
                class="absolute bottom-6 left-1/2 -translate-x-1/2 flex items-center gap-2"
              >
                <button
                  v-for="(_, i) in images"
                  :key="i"
                  @click="currentImage = i"
                  class="w-[10px] h-[10px] rounded-full transition-colors"
                  :class="currentImage === i ? 'bg-[#EF7E20]' : 'bg-[#DDDDDD]'"
                ></button>
              </div>
            </div>

            <!-- Thumbnails -->
            <div class="flex gap-2 lg:gap-4 overflow-x-auto pb-1">
              <button
                v-for="(_, i) in images"
                :key="i"
                @click="currentImage = i"
                class="w-[64px] h-[64px] lg:w-[95px] lg:h-[95px] shrink-0 border rounded-[8px] overflow-hidden flex items-center justify-center bg-white transition-colors"
                :class="
                  currentImage === i ? 'border-[#EF7E20]' : 'border-[#F0F0F0]'
                "
              >
                <img
                  :src="images[i]"
                  class="w-full h-full object-contain mix-blend-multiply"
                />
              </button>
            </div>
          </div>

          <!-- Info column -->
          <div class="flex-1 w-full min-w-0 pt-3 lg:pt-0">
            <!-- Stock Alert -->
            <div
              class="flex flex-wrap items-center justify-between gap-2 px-3 lg:px-4 py-2 lg:py-0 lg:h-[50px] bg-white border border-[#EBD5D3] rounded-[8px] mb-3 lg:mb-6"
            >
              <div
                class="flex items-center gap-2 text-[#FF3F3F] text-[11px] lg:text-[14px]"
              >
                <span
                  class="w-1.5 h-1.5 rounded-full bg-[#FF3F3F] shrink-0"
                ></span>
                <span>{{ p.stockAlert }}</span>
              </div>
              <div
                class="flex items-center gap-2 text-[#FF3F3F] text-[11px] lg:text-[14px]"
              >
                <i class="ri-user-line text-[14px] lg:text-[18px]"></i>
                <span>{{ p.browsingAlert }}</span>
              </div>
            </div>

            <!-- Brand & Badges -->
            <div class="flex items-center gap-2 lg:gap-3 mb-2 lg:mb-4 flex-wrap">
              <span class="text-[#5B93FF] text-[13px] lg:text-[16px] font-bold">{{
                p.brandName
              }}</span>
              <div
                class="flex items-center gap-1 px-2 h-[22px] lg:h-[26px] bg-[#EEF4FA] border border-[#C0D3E9] rounded-[8px] text-[#5B93FF] text-[10px] lg:text-[12px]"
              >
                <i class="ri-check-line text-[12px] lg:text-[14px]"></i>
                <span>{{ p.trustedBrand }}</span>
              </div>
              <span class="text-[#686F77] text-[12px] lg:text-[14px]">{{ p.seller }}</span>
            </div>

            <!-- Product Title -->
            <h2
              class="text-[17px] lg:text-[28px] font-bold text-[#10161E] leading-snug lg:leading-[1.3] mb-2 lg:mb-3"
            >
              {{ p.productTitle }}
            </h2>

            <!-- Stats -->
            <div class="flex flex-col gap-1.5 lg:gap-2 mb-3 lg:mb-6">
              <div class="flex items-center gap-1.5 text-[#686F77] text-[12px] lg:text-[14px]">
                <i class="ri-camera-line text-[14px] lg:text-[16px]"></i>
                <span>{{ p.views }}</span>
              </div>
              <div class="flex items-center gap-3 text-[12px] lg:text-[14px]">
                <div class="flex items-center gap-1.5 font-bold text-[#10161E]">
                  <span>4.8</span>
                  <div class="flex gap-[2px]">
                    <i
                      v-for="n in 4"
                      :key="n"
                      class="ri-star-fill text-[12px] text-[#FFCE00]"
                    ></i>
                    <i class="ri-star-line text-[12px] text-[#DDDDDD]"></i>
                  </div>
                  <span class="text-[#686F77] font-normal">{{
                    p.reviews
                  }}</span>
                </div>
                <span class="text-[#E5E5E5] select-none">|</span>
                <span class="text-[#686F77] text-[12px]">{{ p.sold }}</span>
                <div class="ms-auto relative" ref="shareRef">
                  <button
                    @click.stop="shareOpen = !shareOpen"
                    class="flex items-center gap-1 text-[#10161E] text-[14px] hover:text-[#EF7E20] transition-colors"
                  >
                    <i class="ri-share-line text-[18px]"></i>
                    <span>{{ p.share }}</span>
                  </button>
                  <div
                    v-if="shareOpen"
                    class="absolute end-0 top-[calc(100%+8px)] z-50 bg-white rounded-[16px] shadow-[0_8px_32px_rgba(0,0,0,0.12)] p-3 w-[270px] max-w-[calc(100vw-2rem)] h-[130px] overflow-hidden"
                  >
                    <div class="flex items-center justify-between mb-2">
                      <span class="text-[14px] font-bold text-[#10161E]">{{
                        p.shareTitle
                      }}</span>
                      <button
                        @click="shareOpen = false"
                        class="w-6 h-6 flex items-center justify-center rounded-full hover:bg-[#F0F0F0] transition-colors"
                      >
                        <i class="ri-close-line text-[16px] text-[#10161E]"></i>
                      </button>
                    </div>
                    <div class="grid grid-cols-6 gap-1">
                      <button
                        v-for="item in p.shareIcons"
                        :key="item.key"
                        class="flex flex-col items-center gap-1"
                      >
                        <img
                          :src="item.img"
                          class="w-[32px] h-[32px] object-contain"
                        />
                        <span
                          class="text-[10px] text-[#10161E] text-center leading-tight"
                          >{{ item.label }}</span
                        >
                      </button>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Price Section -->
            <div
              class="bg-white border border-[#E8E8E8] rounded-[12px] lg:rounded-[16px] p-3 lg:p-5 mb-3 lg:mb-6"
            >
              <div class="flex items-center gap-2 lg:gap-3 mb-2.5 lg:mb-4 flex-wrap">
                <span
                  class="text-[20px] lg:text-[32px] font-bold text-[#10161E] leading-none"
                >
                  {{ p.price }}
                  <span class="text-[14px] lg:text-[18px] font-normal">{{ p.currency }}</span>
                </span>
                <span class="text-[13px] lg:text-[18px] text-[#9CA3AF] line-through"
                  >{{ p.originalPrice }} {{ p.currency }}</span
                >
                <span
                  class="bg-[#EF7E20] text-white text-[11px] lg:text-[13px] font-bold px-2 py-0.5 rounded-[24px]"
                  dir="ltr"
                  >{{ p.discountBadge }}</span
                >
              </div>
              <div class="h-[1px] bg-[#9D9D9D] w-full mb-2.5 lg:mb-4"></div>
              <div class="flex items-center gap-2">
                <img src="/images/pay6.png" class="h-[18px] lg:h-[24px] object-contain" />
                <span class="text-[11px] lg:text-[14px] text-[#10161E]">
                  {{ p.installmentPre }}
                  <span class="text-[#32B828] font-bold">{{
                    p.installmentPayments
                  }}</span>
                  {{ p.installmentOf }}
                  <span class="text-[#32B828] font-bold"
                    >{{ p.installmentAmount }} {{ p.currency }}</span
                  >
                  {{ p.installmentWith }} {{ p.installmentProvider }}
                </span>
              </div>
            </div>

            <!-- Color -->
            <div class="mb-3 lg:mb-6">
              <div class="flex items-center gap-2 mb-2 lg:mb-3">
                <span class="text-[12px] lg:text-[14px] text-[#686F77]">{{
                  p.colorLabel
                }}</span>
                <span class="text-[12px] lg:text-[14px] font-bold text-[#10161E]">{{
                  selectedColor
                }}</span>
              </div>
              <div class="flex items-center gap-2 lg:gap-3">
                <button
                  v-for="color in p.colors"
                  :key="color.hex"
                  type="button"
                  @click="selectedColor = color.name"
                  class="w-[20px] h-[20px] lg:w-[24px] lg:h-[24px] rounded-full transition-all"
                  :class="
                    selectedColor === color.name
                      ? 'ring-2 ring-offset-2 ring-[#10161E]'
                      : 'hover:ring-2 hover:ring-offset-1 hover:ring-[#CCCCCC]'
                  "
                  :style="{ backgroundColor: color.hex }"
                ></button>
              </div>
            </div>

            <!-- Size -->
            <div class="mb-4 lg:mb-8">
              <div class="flex items-center justify-between mb-2 lg:mb-3">
                <div class="flex items-center gap-2">
                  <span class="text-[12px] lg:text-[14px] text-[#686F77]">{{
                    p.sizeLabel
                  }}</span>
                  <span class="text-[12px] lg:text-[14px] font-bold text-[#10161E]">{{
                    selectedSize
                  }}</span>
                </div>
                <button
                  @click="sizeChartOpen = true"
                  class="text-[11px] lg:text-[14px] text-[#686F77] hover:text-[#10161E] flex items-center gap-1 transition-colors"
                >
                  <span>{{ p.sizeGuide }}</span>
                  <i :class="[endIcon, 'text-[14px] lg:text-[16px]']"></i>
                </button>
              </div>
              <div class="flex items-center gap-2 lg:gap-3 flex-wrap">
                <button
                  v-for="size in p.sizes"
                  :key="size.label"
                  type="button"
                  :disabled="size.status === 'unavailable'"
                  @click="selectedSize = size.label"
                  class="min-w-[40px] h-[34px] lg:min-w-[48px] lg:h-[40px] px-2.5 lg:px-3 rounded-[8px] text-[12px] lg:text-[14px] relative overflow-hidden transition-colors"
                  :class="
                    selectedSize === size.label
                      ? 'border-2 border-[#EF7E20] bg-[#EF7E20] text-white font-bold'
                      : size.status === 'limited'
                        ? 'border border-[#D4342A] text-[#D4342A] bg-white hover:opacity-80'
                        : size.status === 'unavailable'
                          ? 'border border-[#F0F0F0] text-[#BEBEBE] bg-white cursor-not-allowed'
                          : 'border border-[#E5E5E5] text-[#10161E] bg-white hover:border-[#10161E]'
                  "
                >
                  {{ size.label }}
                  <div
                    v-if="size.status === 'unavailable'"
                    class="absolute inset-0 w-full h-[1px] bg-[#D4342A] top-1/2 -translate-y-1/2 rotate-[-45deg] pointer-events-none"
                  ></div>
                </button>
              </div>
            </div>

            <!-- Mobile fixed bottom action bar (riyaEcom style) -->
            <Teleport to="body">
              <div
                class="lg:hidden fixed bottom-[62px] inset-x-0 z-40 bg-white border-t border-[#E8E8E8] px-4 h-[68px] flex items-center gap-3 transition-transform duration-300 ease-out"
                :class="hideBottomBar ? 'translate-y-[62px]' : 'translate-y-0'"
              >
                <!-- Quantity stepper -->
                <div
                  dir="ltr"
                  class="shrink-0 h-11 flex items-stretch border border-[#E8E8E8] rounded-[12px] overflow-hidden bg-[#F6F6F6]"
                >
                  <button
                    type="button"
                    class="w-11 flex items-center justify-center text-[#091019] hover:bg-gray-100 transition-colors"
                    aria-label="-"
                    @click="quantity > 1 && quantity--"
                  >
                    <i class="ri-subtract-line text-lg"></i>
                  </button>
                  <span
                    class="w-10 flex items-center justify-center bg-white border-x border-[#E8E8E8] text-[14px] font-semibold text-[#091019]"
                  >
                    {{ quantity }}
                  </span>
                  <button
                    type="button"
                    class="w-11 flex items-center justify-center text-[#091019] hover:bg-gray-100 transition-colors"
                    aria-label="+"
                    @click="quantity++"
                  >
                    <i class="ri-add-line text-lg"></i>
                  </button>
                </div>

                <!-- Add to Cart -->
                <button
                  type="button"
                  class="flex-1 h-11 rounded-[12px] bg-[#EF7E20] text-white text-[13px] font-semibold flex items-center justify-center gap-2 hover:opacity-95 transition-opacity"
                  @click="openCartDrawer"
                >
                  <i class="ri-shopping-cart-2-line text-lg"></i>
                  {{ p.addToCart }}
                </button>
              </div>
            </Teleport>

            <!-- Mobile mini-cart drawer (bottom-sheet) -->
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
                  v-if="isCartDrawerOpen"
                  class="lg:hidden fixed inset-0 z-[500] bg-black/40"
                  @click="closeCartDrawer"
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
                  v-if="isCartDrawerOpen"
                  class="lg:hidden fixed bottom-0 inset-x-0 z-[510] bg-white rounded-t-[16px] flex flex-col"
                  style="height: 60vh"
                >
                  <!-- Drag handle -->
                  <div class="shrink-0 flex justify-center pt-3 pb-1">
                    <span class="w-10 h-1 rounded-full bg-[#E8E8E8]" />
                  </div>

                  <!-- Scrollable item area -->
                  <div class="flex-1 overflow-y-auto px-4 pt-3 pb-2">
                    <div class="flex gap-3">
                      <img
                        :src="images[currentImage]"
                        :alt="p.productTitle"
                        class="w-[90px] h-[90px] rounded-[8px] object-cover shrink-0 bg-[#F8F8F8]"
                      />
                      <div class="flex-1 min-w-0">
                        <p class="m-0 text-[13px] font-semibold text-[#10161E] leading-snug line-clamp-2">
                          {{ p.productTitle }}
                        </p>
                        <p class="m-0 mt-0.5 text-[11px] text-[#686F77]">
                          {{ p.brandName }}
                        </p>
                        <div class="mt-1 flex items-center gap-2">
                          <span dir="ltr" class="text-[14px] font-bold text-[#10161E]">
                            {{ p.price }} {{ p.currency }}
                          </span>
                          <span dir="ltr" class="text-[12px] text-[#686F77] line-through">
                            {{ p.originalPrice }} {{ p.currency }}
                          </span>
                        </div>

                        <!-- Variant selects -->
                        <div class="mt-2 flex items-center gap-2">
                          <div class="flex flex-col items-center gap-0.5">
                            <span class="text-[10px] text-[#686F77]">{{ p.colorLabel }}</span>
                            <div class="h-8 px-2 rounded-[8px] border border-[#E8E8E8] bg-white text-[11px] text-[#10161E] min-w-[60px] flex items-center justify-center">
                              {{ selectedColor }}
                            </div>
                          </div>
                          <div class="flex flex-col items-center gap-0.5">
                            <span class="text-[10px] text-[#686F77]">{{ p.sizeLabel }}</span>
                            <div class="h-8 px-2 rounded-[8px] border border-[#E8E8E8] bg-white text-[11px] text-[#10161E] min-w-[52px] flex items-center justify-center">
                              {{ selectedSize }}
                            </div>
                          </div>
                          <div class="flex flex-col items-center gap-0.5">
                            <span class="text-[10px] text-[#686F77]">{{ t.cart.quantity }}</span>
                            <div dir="ltr" class="h-8 flex items-center bg-[#F6F6F6] rounded-[8px] px-1 gap-0.5">
                              <button
                                type="button"
                                class="w-6 h-6 flex items-center justify-center text-[#10161E]"
                                @click="quantity > 1 && quantity--"
                              >
                                <i class="ri-subtract-line text-sm"></i>
                              </button>
                              <span class="w-5 text-center text-[12px] font-medium text-[#10161E]">{{ quantity }}</span>
                              <button
                                type="button"
                                class="w-6 h-6 flex items-center justify-center text-[#10161E]"
                                @click="quantity++"
                              >
                                <i class="ri-add-line text-sm"></i>
                              </button>
                            </div>
                          </div>
                        </div>

                        <!-- Delivery row -->
                        <div class="mt-2 flex items-center gap-2">
                          <div class="flex-1 h-8 flex items-center gap-1.5 bg-[#F6F6F6] rounded-[8px] px-2.5 text-[#10161E]">
                            <i class="ri-truck-line text-sm shrink-0"></i>
                            <span class="text-[10px]">{{ p.estimatedDelivery }}</span>
                          </div>
                          <button
                            type="button"
                            class="text-[#FF3F3F] shrink-0"
                            aria-label="Remove"
                            @click="closeCartDrawer"
                          >
                            <i class="ri-delete-bin-line text-[20px]"></i>
                          </button>
                        </div>
                      </div>
                    </div>
                  </div>

                  <!-- Bottom summary -->
                  <div class="shrink-0 border-t border-[#E8E8E8] px-4 pt-3 pb-4">
                    <!-- Free shipping progress -->
                    <div class="flex items-center gap-2 mb-1.5">
                      <i class="ri-checkbox-circle-line text-[14px] text-[#32B828] shrink-0"></i>
                      <p class="m-0 text-[11px] font-semibold text-[#10161E]">
                        <span class="text-[#32B828]">{{ t.cart.freeShipping }}</span>
                      </p>
                    </div>
                    <div class="h-[4px] rounded-full bg-[#E8E8E8] relative overflow-hidden mb-3">
                      <div class="absolute inset-y-0 start-0 w-[62%] rounded-full bg-[#32B828]" />
                    </div>

                    <!-- Total -->
                    <div class="flex items-center justify-between mb-3">
                      <span class="text-[14px] font-bold text-[#10161E]">{{ t.cart.total }}</span>
                      <span dir="ltr" class="text-[15px] font-bold text-[#10161E]">
                        {{ p.price }} {{ p.currency }}
                      </span>
                    </div>

                    <!-- Buttons -->
                    <div class="flex flex-col gap-2.5">
                      <NuxtLink
                        :to="localePath('/cart')"
                        class="w-full h-11 flex items-center justify-center rounded-[8px] bg-[#F6F6F6] border border-[#E8E8E8] text-[13px] font-semibold text-[#10161E]"
                        @click="closeCartDrawer"
                      >
                        {{ t.cart.title }}
                      </NuxtLink>
                      <NuxtLink
                        :to="localePath('/checkout')"
                        class="w-full h-11 flex items-center justify-center rounded-[8px] bg-[#EF7E20] text-white text-[14px] font-semibold"
                        @click="closeCartDrawer"
                      >
                        {{ t.cart.checkout }}
                      </NuxtLink>
                    </div>
                  </div>
                </div>
              </Transition>
            </Teleport>

            <!-- Actions: Desktop -->
            <div class="hidden lg:flex items-center gap-3 mb-6">
              <div
                class="flex items-center border border-[#E8E8E8] rounded-[8px] h-[48px] w-[114px] overflow-hidden shrink-0"
              >
                <button
                  @click="quantity > 1 && quantity--"
                  class="w-[36px] h-full bg-[#F8F8F8] flex items-center justify-center text-[20px] text-[#10161E] hover:bg-[#E5E5E5] transition-colors"
                >
                  -
                </button>
                <div
                  class="flex-1 h-full flex items-center justify-center text-[16px] font-bold text-[#10161E] bg-white"
                >
                  {{ quantity }}
                </div>
                <button
                  @click="quantity++"
                  class="w-[36px] h-full bg-[#F8F8F8] flex items-center justify-center text-[20px] text-[#10161E] hover:bg-[#E5E5E5] transition-colors"
                >
                  +
                </button>
              </div>
              <button
                class="flex-1 h-[48px] bg-[#EF7E20] text-white text-[16px] font-bold hover:bg-[#D66915] transition-colors"
              >
                {{ p.addToCart }}
              </button>
              <button
                class="flex-1 h-[48px] bg-white border border-[#EF7E20] text-[#EF7E20] text-[16px] font-bold hover:bg-orange-50 transition-colors"
                @click="router.push(localePath('/checkout'))"
              >
                {{ p.buyNow }}
              </button>
              <button
                class="w-[48px] h-[48px] bg-white border border-[#F0F0F0] rounded-[8px] flex items-center justify-center text-[#FF3F3F] hover:bg-gray-50 transition-colors shrink-0"
              >
                <i class="ri-heart-fill text-[24px]"></i>
              </button>
            </div>

            <!-- Banner Offer -->
            <div
              class="mb-4 lg:mb-6 rounded-[8px] overflow-hidden h-[80px] lg:h-[150px] bg-[#FFEBDA]"
            >
              <img
                src="/images/offer2.png"
                class="w-full h-full object-contain lg:object-cover"
              />
            </div>

            <!-- Payment cards -->
            <h3 class="text-[13px] lg:text-[16px] font-bold text-[#10161E] mb-2 lg:mb-3">
              {{ p.paymentMethodsTitle }}
            </h3>
            <div class="grid grid-cols-2 gap-2 lg:gap-4 mb-4 lg:mb-6">
              <div
                v-for="card in p.paymentCards"
                :key="card.img"
                class="rounded-[8px] p-2.5 lg:p-4 flex flex-col items-start gap-2 lg:gap-3 justify-center border"
                :style="{ background: card.bg, borderColor: card.border }"
              >
                <div class="flex items-center justify-between w-full">
                  <img :src="card.img" class="h-[16px] lg:h-[20px] object-contain" />
                  <i :class="[endIcon, 'text-[#10161E] text-[14px] lg:text-[16px]']"></i>
                </div>
                <span class="text-[10px] lg:text-[12px] text-[#10161E] leading-snug">{{ card.text }}</span>
              </div>
            </div>

            <!-- Trust cards -->
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-2 lg:gap-3 mb-4 lg:mb-6">
              <div
                v-for="card in p.trustCards"
                :key="card.img"
                class="flex flex-col lg:flex-row items-center lg:items-center gap-1.5 lg:gap-3 bg-white border border-[#F0F0F0] rounded-[8px] p-2.5 lg:p-4 text-center lg:text-start"
              >
                <div
                  class="w-[32px] h-[32px] lg:w-[40px] lg:h-[40px] bg-[#F8F8F8] rounded-full flex items-center justify-center shrink-0"
                >
                  <img :src="card.img" class="w-[16px] h-[16px] lg:w-[20px] lg:h-[20px]" />
                </div>
                <div>
                  <div
                    class="text-[11px] lg:text-[14px] font-bold text-[#10161E] mb-0.5 lg:mb-1"
                  >
                    {{ card.title }}
                  </div>
                  <div class="text-[10px] lg:text-[12px] text-[#686F77] leading-tight">
                    {{ card.desc }}
                  </div>
                </div>
              </div>
            </div>

            <!-- Estimated Delivery -->
            <div
              class="flex items-start gap-2.5 lg:gap-3 bg-[#ECFDF3] border border-[#DEEBDD] rounded-[12px] lg:rounded-[16px] p-3 lg:p-5"
            >
              <i class="ri-map-pin-line text-[18px] lg:text-[24px] text-[#32B828] mt-0.5 lg:mt-1"></i>
              <div>
                <div class="text-[12px] lg:text-[14px] font-bold text-[#32B828] mb-0.5 lg:mb-1">
                  {{ p.estimatedDelivery }}
                </div>
                <div class="text-[11px] lg:text-[12px] text-[#32B828]">
                  {{ p.orderWithin }}
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <div class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10">
      <div class="h-[1px] bg-[#CECECE] w-full my-6 lg:my-10"></div>
    </div>

    <div class="bg-[#F8F8F8]">
      <div class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10 pt-[10px] pb-3">
        <!-- Tabs Section -->
        <ProductTabs />
      </div>
    </div>

    <div class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10 pb-[60px] lg:pb-3">
      <!-- You May Also Like -->
      <ProductCompleteLook />

      <!-- Products You May Like -->
      <ProductYouMayLike />

      <!-- Best Sellers -->
      <ProductSuggestedProducts />
    </div>
  </div>

  <!-- Size Chart Modal -->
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
        v-if="sizeChartOpen"
        class="fixed inset-0 bg-black/50 z-[100] flex items-center justify-center p-4"
        @click.self="sizeChartOpen = false"
      >
        <div
          class="relative bg-white rounded-[8px] p-[8px] max-w-[90vw] max-h-[90vh]"
        >
          <button
            @click="sizeChartOpen = false"
            class="absolute top-[8px] end-[8px] w-8 h-8 flex items-center justify-center rounded-full bg-white hover:bg-[#F0F0F0] transition-colors shadow-sm"
          >
            <i class="ri-close-line text-[20px] text-[#10161E]"></i>
          </button>
          <img
            src="/images/sizeChart.jpg"
            class="block max-w-full max-h-[80vh] rounded-[4px] object-contain"
          />
        </div>
      </div>
    </transition>
  </Teleport>
</template>
