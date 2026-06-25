<script setup lang="ts">
const { t, locale, localePath } = useLocale();

const cartItems = ref([
  {
    id: "guest_208100_xl",
    quantity: 2,
    size: "xl",
    color: "black",
    price: 200,
    old_price: 240,
    product: {
      name_en: "Women basic short blouse with long sleeves and round neck",
      name_ar: "بلوزة قصيرة أساسية بأكمام طويلة و ياقة دائرية للنساء",
      image: "/images/p1.png",
      brand: { name: { en: "Tommy Life", ar: "تومي لايف" } },
      sizes: [
        { id: 1, name: { en: "xl", ar: "xl" } },
        { id: 2, name: { en: "l", ar: "l" } },
        { id: 3, name: { en: "m", ar: "m" } },
      ],
      colors: [
        { id: 1, key: "black", name: { en: "Black", ar: "أسود" } },
        { id: 2, key: "white", name: { en: "White", ar: "أبيض" } },
      ],
    },
  },
  {
    id: "guest_208100_l",
    quantity: 1,
    size: "l",
    color: "white",
    price: 180,
    old_price: 220,
    product: {
      name_en: "Women basic short blouse with long sleeves and round neck",
      name_ar: "بلوزة قصيرة أساسية بأكمام طويلة و ياقة دائرية للنساء",
      image: "/images/p2.png",
      brand: { name: { en: "Tommy Life", ar: "تومي لايف" } },
      sizes: [
        { id: 1, name: { en: "xl", ar: "xl" } },
        { id: 2, name: { en: "l", ar: "l" } },
        { id: 3, name: { en: "m", ar: "m" } },
      ],
      colors: [
        { id: 1, key: "black", name: { en: "Black", ar: "أسود" } },
        { id: 2, key: "white", name: { en: "White", ar: "أبيض" } },
      ],
    },
  },
]);

const productName = (p: { name_ar: string; name_en: string }) =>
  locale.value === "ar" ? p.name_ar : p.name_en;

const brandName = (b: { name: { en: string; ar: string } }) =>
  b.name[locale.value as "en" | "ar"];

const hideBottomBar = useState<boolean>("hideBottomBar", () => false);

const total = computed(() =>
  cartItems.value
    .reduce((sum, i) => sum + i.price * i.quantity, 0)
    .toFixed(2)
);

const increment = (item: (typeof cartItems.value)[number]) => {
  item.quantity++;
};
const decrement = (item: (typeof cartItems.value)[number]) => {
  if (item.quantity > 1) item.quantity--;
};
const removeItem = (id: string) => {
  cartItems.value = cartItems.value.filter((i) => i.id !== id);
};
</script>

<template>
  <div class="bg-white lg:bg-[#FAFAFA]">
    <div
      class="max-w-[1280px] mx-auto lg:px-8 lg:py-8 pb-8 lg:pb-16 lg:grid lg:grid-cols-[1fr_360px] lg:gap-8 lg:items-start"
    >
      <div
        class="min-w-0 lg:bg-white lg:rounded-[16px] lg:border lg:border-[#E8E8E8] lg:p-6"
      >
        <!-- Cart items -->
        <div class="px-4 pt-4 lg:px-0 lg:pt-0 flex flex-col gap-4 lg:gap-6">
          <div
            v-for="item in cartItems"
            :key="item.id"
            class="flex gap-3 lg:gap-5 lg:pb-6 lg:border-b lg:border-[#F0F0F0] lg:last:border-b-0 lg:last:pb-0"
          >
            <!-- Image -->
            <img
              :src="item.product.image"
              :alt="productName(item.product)"
              class="w-[90px] h-[90px] lg:w-[120px] lg:h-[120px] rounded-[8px] object-cover shrink-0 bg-[#F8F8F8]"
            />

            <!-- Details -->
            <div class="flex-1 min-w-0">
              <p
                class="m-0 text-[13px] lg:text-[15px] font-semibold text-[#10161E] leading-snug line-clamp-2"
              >
                {{ productName(item.product) }}
              </p>
              <p class="m-0 mt-0.5 lg:mt-1 text-[11px] lg:text-[13px] text-[#686F77]">
                {{ brandName(item.product.brand) }}
              </p>
              <div class="mt-1 lg:mt-2 flex items-center gap-2">
                <span dir="ltr" class="text-[14px] lg:text-[16px] font-bold text-[#10161E]">
                  {{ item.price }} {{ t.cart.currency }}
                </span>
                <span
                  dir="ltr"
                  class="text-[12px] lg:text-[13px] text-[#686F77] line-through"
                >
                  {{ item.old_price }} {{ t.cart.currency }}
                </span>
              </div>

              <!-- Variant controls -->
              <div class="mt-2 lg:mt-3 flex items-end gap-2 lg:gap-3">
                <div class="flex flex-col items-center gap-0.5 lg:gap-1">
                  <span class="text-[10px] lg:text-[12px] text-[#686F77]">{{ t.cart.quantity }}</span>
                  <div
                    dir="ltr"
                    class="h-8 lg:h-9 flex items-center bg-[#F6F6F6] rounded-[8px] px-1"
                  >
                    <button
                      type="button"
                      class="w-6 h-6 lg:w-7 lg:h-7 flex items-center justify-center text-[#10161E] hover:opacity-70"
                      aria-label="-"
                      @click="decrement(item)"
                    >
                      <i class="ri-subtract-line text-sm lg:text-base"></i>
                    </button>
                    <span class="w-5 lg:w-6 text-center text-[12px] lg:text-[13px] font-medium text-[#10161E]">
                      {{ item.quantity }}
                    </span>
                    <button
                      type="button"
                      class="w-6 h-6 lg:w-7 lg:h-7 flex items-center justify-center text-[#10161E] hover:opacity-70"
                      aria-label="+"
                      @click="increment(item)"
                    >
                      <i class="ri-add-line text-sm lg:text-base"></i>
                    </button>
                  </div>
                </div>

                <div class="flex flex-col items-center gap-0.5 lg:gap-1">
                  <span class="text-[10px] lg:text-[12px] text-[#686F77]">{{ t.cart.size }}</span>
                  <select
                    v-model="item.size"
                    class="h-8 lg:h-9 px-2 rounded-[8px] border border-[#E8E8E8] bg-white text-[11px] lg:text-[12px] text-[#10161E]"
                  >
                    <option
                      v-for="s in item.product.sizes"
                      :key="s.id"
                      :value="s.name.en"
                    >
                      {{ s.name[locale as "en" | "ar"] }}
                    </option>
                  </select>
                </div>

                <div class="flex flex-col items-center gap-0.5 lg:gap-1">
                  <span class="text-[10px] lg:text-[12px] text-[#686F77]">{{ t.cart.color }}</span>
                  <select
                    v-model="item.color"
                    class="h-8 lg:h-9 px-2 rounded-[8px] border border-[#E8E8E8] bg-white text-[11px] lg:text-[12px] text-[#10161E]"
                  >
                    <option
                      v-for="c in item.product.colors"
                      :key="c.id"
                      :value="c.key"
                    >
                      {{ c.name[locale as "en" | "ar"] }}
                    </option>
                  </select>
                </div>
              </div>

              <!-- Delivery + remove -->
              <div class="mt-2 lg:mt-3 flex items-center gap-2 lg:gap-3">
                <div
                  class="flex-1 h-8 lg:h-9 flex items-center gap-1.5 lg:gap-2 bg-[#F6F6F6] rounded-[8px] px-2.5 lg:px-3 text-[#686F77]"
                >
                  <i class="ri-truck-line text-sm lg:text-base shrink-0"></i>
                  <span class="text-[10px] lg:text-[11px]">{{ t.cart.deliveryBy }}</span>
                </div>
                <button
                  type="button"
                  class="text-[#FF3F3F] hover:opacity-70 transition-opacity shrink-0"
                  :aria-label="t.cart.remove"
                  @click="removeItem(item.id)"
                >
                  <i class="ri-delete-bin-line text-[20px]"></i>
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- Free shipping banner -->
        <div
          class="mx-4 lg:mx-0 mt-4 lg:mt-6 rounded-[16px] p-[1px]"
          style="background: linear-gradient(90deg, #390049 0%, #9f0bc9 100%)"
        >
          <div class="bg-white rounded-[15px] px-4 py-3">
            <div class="flex items-center justify-between gap-3">
              <div class="flex items-center gap-2 min-w-0">
                <i class="ri-truck-line text-xl text-[#10161E] shrink-0"></i>
                <p class="m-0 text-[12px] font-semibold text-[#10161E] leading-snug">
                  {{ t.cart.shippingAddText }}
                  <span class="text-[#EF7E20]">{{ t.cart.shippingAmount }}</span>
                  {{ t.cart.congratsPrefix }}
                  <span class="text-[#EF7E20]">{{ t.cart.freeShipping }}</span>
                  {{ t.cart.congratsSuffix }}
                </p>
              </div>
              <span
                class="shrink-0 bg-[#EF7E20] text-white text-[11px] font-semibold px-3 py-1 rounded-[24px] whitespace-nowrap"
              >
                {{ t.cart.limitedTime }}
              </span>
            </div>
            <div
              class="mt-3 relative h-[5px] rounded-full bg-[#F0F0F0] overflow-hidden"
            >
              <div
                class="absolute inset-y-0 start-0 w-[62%] rounded-full"
                style="background: linear-gradient(90deg, #ffbf8b 0%, #ef7e20 100%)"
              />
            </div>
          </div>
        </div>
      </div>

      <!-- Sidebar summary (desktop) / sticky footer (mobile) -->
      <div class="lg:bg-white lg:rounded-[16px] lg:border lg:border-[#E8E8E8] lg:p-6 lg:sticky lg:top-[180px]">
        <div class="hidden lg:block">
          <h2 class="m-0 text-[16px] font-bold text-[#10161E] mb-4">
            {{ t.cart.total }}
          </h2>
          <div class="flex items-center justify-between mb-4">
            <span class="text-[14px] text-[#686F77]">{{ t.cart.total }}</span>
            <span dir="ltr" class="text-[18px] font-bold text-[#10161E]">
              {{ total }} {{ t.cart.currency }}
            </span>
          </div>
          <NuxtLink
            :to="localePath('/checkout')"
            class="w-full h-12 bg-[#EF7E20] text-white text-[14px] font-semibold flex items-center justify-center hover:opacity-90 transition-opacity rounded-[8px]"
          >
            {{ t.cart.checkout }}
          </NuxtLink>
        </div>

        <!-- Mobile sticky footer -->
        <div
          class="lg:hidden fixed bottom-[62px] inset-x-0 z-30 bg-white border-t border-[#E8E8E8] px-4 py-3 flex items-center justify-between gap-3 transition-transform duration-300 ease-out"
          :class="hideBottomBar ? 'translate-y-[62px]' : 'translate-y-0'"
        >
          <div class="min-w-0">
            <p class="m-0 text-[11px] text-[#686F77]">{{ t.cart.total }}</p>
            <p dir="ltr" class="m-0 text-[16px] font-bold text-[#10161E]">
              {{ total }} {{ t.cart.currency }}
            </p>
          </div>
          <NuxtLink
            :to="localePath('/checkout')"
            class="flex-1 max-w-[200px] h-11 bg-[#EF7E20] text-white text-[13px] font-semibold flex items-center justify-center hover:opacity-90 transition-opacity rounded-[12px]"
          >
            {{ t.cart.checkout }}
          </NuxtLink>
        </div>
      </div>
    </div>
  </div>
</template>
