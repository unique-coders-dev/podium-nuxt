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

onMounted(() => document.addEventListener("click", handleShareClickOutside));
onUnmounted(() =>
  document.removeEventListener("click", handleShareClickOutside),
);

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
    <div class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10 pt-2">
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

    <div class="bg-[#F8F8F8]">
      <div class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10">
        <div class="flex flex-col lg:flex-row gap-10 items-start">
          <!-- Image column -->
          <div class="w-full lg:w-[560px] shrink-0">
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
          <div class="flex-1 w-full min-w-0">
            <!-- Stock Alert -->
            <div
              class="flex flex-wrap items-center justify-between gap-2 px-3 lg:px-4 py-2.5 lg:py-0 lg:h-[50px] bg-white border border-[#EBD5D3] rounded-[8px] mb-6"
            >
              <div
                class="flex items-center gap-2 text-[#FF3F3F] text-[12px] lg:text-[14px]"
              >
                <span
                  class="w-1.5 h-1.5 rounded-full bg-[#FF3F3F] shrink-0"
                ></span>
                <span>{{ p.stockAlert }}</span>
              </div>
              <div
                class="flex items-center gap-2 text-[#FF3F3F] text-[12px] lg:text-[14px]"
              >
                <i class="ri-user-line text-[16px] lg:text-[18px]"></i>
                <span>{{ p.browsingAlert }}</span>
              </div>
            </div>

            <!-- Brand & Badges -->
            <div class="flex items-center gap-3 mb-4">
              <span class="text-[#5B93FF] text-[16px] font-bold">{{
                p.brandName
              }}</span>
              <div
                class="flex items-center gap-1 px-2 h-[26px] bg-[#EEF4FA] border border-[#C0D3E9] rounded-[8px] text-[#5B93FF] text-[12px]"
              >
                <i class="ri-check-line text-[14px]"></i>
                <span>{{ p.trustedBrand }}</span>
              </div>
              <span class="text-[#686F77] text-[14px]">{{ p.seller }}</span>
            </div>

            <!-- Product Title -->
            <h2
              class="text-[20px] lg:text-[28px] font-bold text-[#10161E] leading-[1.3] mb-3"
            >
              {{ p.productTitle }}
            </h2>

            <!-- Stats -->
            <div class="flex flex-col gap-2 mb-6">
              <div class="flex items-center gap-1.5 text-[#686F77] text-[14px]">
                <i class="ri-camera-line text-[16px]"></i>
                <span>{{ p.views }}</span>
              </div>
              <div class="flex items-center gap-3 text-[14px]">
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
              class="bg-white border border-[#E8E8E8] rounded-[16px] p-5 mb-6"
            >
              <div class="flex items-center gap-3 mb-4">
                <span
                  class="text-[26px] lg:text-[32px] font-bold text-[#10161E] leading-none"
                >
                  {{ p.price }}
                  <span class="text-[18px] font-normal">{{ p.currency }}</span>
                </span>
                <span class="text-[18px] text-[#9CA3AF] line-through ms-2"
                  >{{ p.originalPrice }} {{ p.currency }}</span
                >
                <span
                  class="bg-[#EF7E20] text-white text-[13px] font-bold px-2 py-0.5 rounded-[24px]"
                  dir="ltr"
                  >{{ p.discountBadge }}</span
                >
              </div>
              <div class="h-[1px] bg-[#9D9D9D] w-full mb-4"></div>
              <div class="flex items-center gap-2">
                <img src="/images/pay6.png" class="h-[24px] object-contain" />
                <span class="text-[14px] text-[#10161E]">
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
            <div class="mb-6">
              <div class="flex items-center gap-2 mb-3">
                <span class="text-[14px] text-[#686F77]">{{
                  p.colorLabel
                }}</span>
                <span class="text-[14px] font-bold text-[#10161E]">{{
                  selectedColor
                }}</span>
              </div>
              <div class="flex items-center gap-3">
                <button
                  v-for="color in p.colors"
                  :key="color.hex"
                  type="button"
                  @click="selectedColor = color.name"
                  class="w-[24px] h-[24px] rounded-full transition-all"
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
            <div class="mb-8">
              <div class="flex items-center justify-between mb-3">
                <div class="flex items-center gap-2">
                  <span class="text-[14px] text-[#686F77]">{{
                    p.sizeLabel
                  }}</span>
                  <span class="text-[14px] font-bold text-[#10161E]">{{
                    selectedSize
                  }}</span>
                </div>
                <button
                  @click="sizeChartOpen = true"
                  class="text-[14px] text-[#686F77] hover:text-[#10161E] flex items-center gap-1 transition-colors"
                >
                  <span>{{ p.sizeGuide }}</span>
                  <i :class="[endIcon, 'text-[16px]']"></i>
                </button>
              </div>
              <div class="flex items-center gap-3 flex-wrap">
                <button
                  v-for="size in p.sizes"
                  :key="size.label"
                  type="button"
                  :disabled="size.status === 'unavailable'"
                  @click="selectedSize = size.label"
                  class="min-w-[48px] h-[40px] px-3 rounded-[8px] text-[14px] relative overflow-hidden transition-colors"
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

            <!-- Actions -->
            <!-- Mobile -->
            <div class="flex flex-col gap-3 mb-6 lg:hidden">
              <div class="grid grid-cols-2 gap-3">
                <button
                  class="h-[48px] bg-[#EF7E20] text-white text-[15px] font-bold hover:bg-[#D66915] transition-colors"
                >
                  {{ p.addToCart }}
                </button>
                <button
                  class="h-[48px] bg-white border border-[#EF7E20] text-[#EF7E20] text-[15px] font-bold hover:bg-orange-50 transition-colors"
                  @click="router.push(localePath('/checkout'))"
                >
                  {{ p.buyNow }}
                </button>
              </div>
              <div class="flex items-center gap-3">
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
                  class="flex-1 h-[48px] bg-white border border-[#F0F0F0] rounded-[8px] flex items-center justify-center text-[#FF3F3F] hover:bg-gray-50 transition-colors"
                >
                  <i class="ri-heart-fill text-[24px]"></i>
                </button>
              </div>
            </div>
            <!-- Desktop -->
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
              class="mb-6 rounded-[8px] overflow-hidden h-[150px] bg-[#FFEBDA]"
            >
              <img
                src="/images/offer2.png"
                class="w-full h-full object-cover"
              />
            </div>

            <!-- Payment cards -->
            <h3 class="text-[16px] font-bold text-[#10161E] mb-3">
              {{ p.paymentMethodsTitle }}
            </h3>
            <div class="grid grid-cols-2 gap-4 mb-6">
              <div
                v-for="card in p.paymentCards"
                :key="card.img"
                class="rounded-[8px] p-4 flex flex-col items-start gap-3 justify-center border"
                :style="{ background: card.bg, borderColor: card.border }"
              >
                <div class="flex items-center justify-between w-full">
                  <img :src="card.img" class="h-[20px] object-contain" />
                  <i :class="[endIcon, 'text-[#10161E] text-[16px]']"></i>
                </div>
                <span class="text-[12px] text-[#10161E]">{{ card.text }}</span>
              </div>
            </div>

            <!-- Trust cards -->
            <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 mb-6">
              <div
                v-for="card in p.trustCards"
                :key="card.img"
                class="flex flex-col lg:flex-row items-center lg:items-center gap-2 lg:gap-3 bg-white border border-[#F0F0F0] rounded-[8px] p-3 lg:p-4 text-center lg:text-start"
              >
                <div
                  class="w-[40px] h-[40px] bg-[#F8F8F8] rounded-full flex items-center justify-center shrink-0"
                >
                  <img :src="card.img" class="w-[20px] h-[20px]" />
                </div>
                <div>
                  <div
                    class="text-[13px] lg:text-[14px] font-bold text-[#10161E] mb-0.5 lg:mb-1"
                  >
                    {{ card.title }}
                  </div>
                  <div class="text-[11px] lg:text-[12px] text-[#686F77]">
                    {{ card.desc }}
                  </div>
                </div>
              </div>
            </div>

            <!-- Estimated Delivery -->
            <div
              class="flex items-start gap-3 bg-[#ECFDF3] border border-[#DEEBDD] rounded-[16px] p-5"
            >
              <i class="ri-map-pin-line text-[24px] text-[#32B828] mt-1"></i>
              <div>
                <div class="text-[14px] font-bold text-[#32B828] mb-1">
                  {{ p.estimatedDelivery }}
                </div>
                <div class="text-[12px] text-[#32B828]">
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

    <div class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10 pb-3">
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
