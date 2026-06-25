<script setup lang="ts">
const { t, locale, localePath } = useLocale();
const router = useRouter();

const headerPayments = [
  "/images/pay5.png",
  "/images/pay7.png",
  "/images/pay3.png",
  "/images/pay2.png",
  "/images/pay4.png",
  "/images/pay1.png",
];

const cartItems = ref(
  [1, 2].map((i) => ({
    id: `guest_20810${i}_xl`,
    quantity: 2,
    size: "xl",
    color: "black",
    selected: true,
    price: 200,
    old_price: "95.00",
    product: {
      name_en: "Women basic short blouse with long sleeves and round neck",
      name_ar: "بلوزة قصيرة أساسية بأكمام طويلة و ياقة دائرية للنساء",
      image: "/images/p1.png",
      brand: { name: { en: "Tommy Life", ar: "تومي لايف" } },
      sizes: ["xl", "l", "m"],
      colors: [
        { key: "black", name: { en: "Black", ar: "أسود" } },
        { key: "white", name: { en: "White", ar: "أبيض" } },
      ],
    },
  })),
);

const selectAll = ref(true);
const isLoginOpen = ref(false);
const isLoggedIn = ref(false);
const selectedAddress = ref("AAAA4586");

const addresses = [
  {
    code: "ASMM16398",
    type: { ar: "المنزل", en: "Home" },
    address: {
      ar: "شارع الملك عبدالله,حي الورود, مدينة الرياض",
      en: "King Abdullah St, Al Wurud, Riyadh",
    },
  },
  {
    code: "MSMM2004",
    type: { ar: "المكتب", en: "Office" },
    address: {
      ar: "شارع الملك عبدالله,حي الورود, مدينة الرياض",
      en: "King Abdullah St, Al Wurud, Riyadh",
    },
  },
  {
    code: "AAAA4586",
    type: { ar: "المصنع", en: "Factory" },
    address: {
      ar: "شارع الملك عبدالله,حي الورود, مدينة الرياض",
      en: "King Abdullah St, Al Wurud, Riyadh",
    },
  },
  {
    code: "MSMT21895",
    type: { ar: "المزرعة", en: "Farm" },
    address: {
      ar: "شارع الملك عبدالله,حي الورود, مدينة الرياض",
      en: "King Abdullah St, Al Wurud, Riyadh",
    },
  },
];

const onVerified = () => {
  isLoginOpen.value = false;
  isLoggedIn.value = true;
};
const showNewAddressForm = ref(false);
const deliveryMethod = ref<"home" | "branch">("home");
const selectedBranch = ref("");
const branchOpen = ref(false);
const branches = [
  { en: "Riyadh Branch - Al Olaya", ar: "فرع الرياض - العليا" },
  { en: "Riyadh Branch - Al Malaz", ar: "فرع الرياض - الملز" },
  { en: "Riyadh Branch - Al Murabbaa", ar: "فرع الرياض - المربع" },
  { en: "Riyadh Branch - Al Sulimaniyah", ar: "فرع الرياض - السليمانية" },
  { en: "Riyadh Branch - Al Nuzha", ar: "فرع الرياض - النزهة" },
  { en: "Riyadh Branch - Al Rawdah", ar: "فرع الرياض - الروضة" },
];
const showDeliveryForm = computed(
  () =>
    deliveryMethod.value === "home" &&
    (!isLoggedIn.value || !selectedAddress.value || showNewAddressForm.value),
);
const coupon = ref("");
const paymentMethod = ref("applepay");
const billing = ref("same");
const saveInfo = ref(false);
const sendNews = ref(false);

const paymentOptions = computed(() => [
  {
    key: "applepay",
    label: t.value.checkout.applePay,
    icons: ["/images/pay2.png"],
  },
  {
    key: "card",
    label: t.value.checkout.creditCard,
    icons: ["/images/pay1.png", "/images/pay3.png", "/images/pay4.png"],
  },
  {
    key: "tamara",
    label: t.value.checkout.tamara,
    icons: ["/images/pay5.png"],
  },
  { key: "tabby", label: t.value.checkout.tabby, icons: ["/images/pay7.png"] },
]);

const currency = computed(() => t.value.cart.currency);

const hideBottomBar = useState<boolean>("hideBottomBar", () => false);
</script>

<template>
  <main class="min-h-[60vh] py-0 lg:py-8">
    <!-- DESKTOP -->
    <div
      class="hidden lg:grid max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-12 gap-8 lg:grid-cols-[1.4fr_1fr] items-start"
    >
      <!-- Checkout form card -->
      <div
        class="bg-white shadow-[0px_4px_20px_0px_#64646426] p-6"
      >
        <div class="flex flex-col items-center">
          <NuxtLink :to="localePath('/')">
          <img src="/images/brandLogo.png" alt="Podium" class="h-9 w-auto" />
        </NuxtLink>
          <div dir="ltr" class="mt-3 flex items-center gap-1.5">
            <img
              v-for="pay in headerPayments"
              :key="pay"
              :src="pay"
              alt="Payment"
              class="h-[18px] w-auto max-w-[34px] object-contain rounded-[3px]"
            />
          </div>
        </div>

        <template v-if="!isLoggedIn">
          <div class="mt-6 flex items-center justify-between">
            <h2 class="m-0 text-[15px] font-bold text-[#091019]">
              {{ t.checkout.contactMethod }}
            </h2>
            <button
              class="text-[12px] text-[#091019] underline"
              @click="isLoginOpen = true"
            >
              {{ t.checkout.login }}
            </button>
          </div>
          <div class="mt-3 flex gap-2">
            <input
              type="text"
              :placeholder="t.checkout.phonePlaceholder"
              class="flex-1 min-w-0 h-11 px-4 rounded-[10px] border border-[#091019] bg-white text-[13px] placeholder:text-gray-400"
            />
            <button
              class="shrink-0 h-11 px-3 rounded-[10px] border border-[#091019] bg-white flex items-center gap-1.5 text-[13px] text-[#091019]"
            >
              <span>🇸🇦</span><span dir="ltr">+965</span
              ><i class="ri-arrow-down-s-line text-base" />
            </button>
          </div>
        </template>

        <template v-else>
          <h2 class="m-0 mt-6 text-[15px] font-bold text-[#091019]">
            {{ t.checkout.welcome }}
          </h2>
          <p class="m-0 mt-2 text-[13px] text-[#091019]">
            {{ t.checkout.deliverTo }}
          </p>
          <div class="mt-3 grid sm:grid-cols-2 gap-3">
            <div
              v-for="addr in addresses"
              :key="addr.code"
              role="radio"
              tabindex="0"
              :aria-checked="selectedAddress === addr.code"
              class="bg-white border rounded-[8px] p-3 cursor-pointer focus:outline-none"
              :class="
                selectedAddress === addr.code
                  ? 'border-[#EF7E20]'
                  : 'border-gray-200'
              "
              @click="
                selectedAddress = addr.code;
                showNewAddressForm = false;
              "
              @keydown.space.prevent="
                selectedAddress = addr.code;
                showNewAddressForm = false;
              "
              @keydown.enter.prevent="
                selectedAddress = addr.code;
                showNewAddressForm = false;
              "
            >
              <div class="flex items-center justify-between gap-2">
                <span class="text-[11px] text-[#64768C]"
                  >{{ t.checkout.nationalAddress }}
                  <span dir="ltr">{{ addr.code }}</span></span
                >
                <button class="text-[#091019]" @click.stop>
                  <i class="ri-pencil-line text-base" />
                </button>
              </div>
              <p
                class="m-0 mt-1.5 flex items-center gap-1 text-[12px] font-semibold text-[#32B828]"
              >
                <i class="ri-map-pin-2-line text-sm" />{{ addr.type[locale] }}
              </p>
              <div class="mt-1.5 flex items-center gap-2">
                <input
                  v-model="selectedAddress"
                  type="radio"
                  :value="addr.code"
                  name="address-d"
                  class="w-4 h-4 accent-[#EF7E20] shrink-0 pointer-events-none"
                  tabindex="-1"
                  aria-hidden="true"
                />
                <span class="text-[12px] text-[#091019]">{{
                  addr.address[locale]
                }}</span>
              </div>
            </div>
          </div>
          <div class="mt-4 flex justify-end">
            <button
              class="border border-[#EF7E20] text-[#EF7E20] text-[12px] font-semibold px-4 py-1.5 rounded-[8px]"
              @click="showNewAddressForm = true"
            >
              {{ t.checkout.addNewAddress }}
            </button>
          </div>
        </template>

        <!-- Delivery method cards -->
        <div class="mt-6 flex items-center justify-center gap-3">
          <button
            class="w-[130px] h-[90px] flex flex-col items-center justify-center gap-2 rounded-[24px] border transition-colors"
            :class="
              deliveryMethod === 'home'
                ? 'bg-[#EF7E20] border-[#EF7E20] text-white'
                : 'bg-[#F8F8F8] border-[#F0F0F0] text-[#686F77]'
            "
            @click="deliveryMethod = 'home'"
          >
            <i class="ri-home-line text-[24px]" />
            <span class="text-[12px] font-semibold">{{
              t.checkout.homeDelivery
            }}</span>
          </button>
          <button
            class="w-[130px] h-[90px] flex flex-col items-center justify-center gap-2 rounded-[24px] border transition-colors"
            :class="
              deliveryMethod === 'branch'
                ? 'bg-[#EF7E20] border-[#EF7E20] text-white'
                : 'bg-[#F8F8F8] border-[#F0F0F0] text-[#686F77]'
            "
            @click="deliveryMethod = 'branch'"
          >
            <i class="ri-bank-line text-[24px]" />
            <span class="text-[12px] font-semibold">{{
              t.checkout.pickFromBranch
            }}</span>
          </button>
        </div>

        <!-- Home delivery form -->
        <template v-if="showDeliveryForm">
          <h2 class="m-0 mt-6 text-[15px] font-bold text-[#091019]">
            {{ t.checkout.delivery }}
          </h2>
          <p class="m-0 mt-2 text-[12px] text-[#091019]">
            {{ t.checkout.nationalAddressNote }}
          </p>
          <input
            type="text"
            :placeholder="t.checkout.countryRegion"
            class="mt-3 w-full h-11 px-4 rounded-full border border-[#FF3F3F] bg-white text-[13px] text-[#FF3F3F] placeholder:text-[#FF3F3F]"
          />
          <p class="m-0 mt-1.5 text-[11px] text-[#FF3F3F]">
            {{ t.checkout.nationalAddressError }}
          </p>
          <p class="m-0 mt-3 text-[12px] font-semibold text-[#091019]">
            {{ t.checkout.howToGet }}
          </p>
          <div class="mt-4 flex flex-col gap-3">
            <div class="relative">
              <select
                class="w-full h-11 px-4 rounded-full bg-[#F6F6F6] text-[12px] text-[#64768C] appearance-none"
              >
                <option>{{ t.checkout.countryRegion }}</option>
              </select>
              <i
                class="ri-arrow-down-s-line absolute end-4 top-1/2 -translate-y-1/2 text-base text-[#64768C] pointer-events-none"
              />
            </div>
            <div class="grid grid-cols-2 gap-3">
              <input
                type="text"
                :placeholder="t.checkout.lastName"
                class="h-11 px-4 rounded-full bg-[#F6F6F6] text-[12px] placeholder:text-[#64768C]"
              />
              <input
                type="text"
                :placeholder="t.checkout.firstName"
                class="h-11 px-4 rounded-full bg-[#F6F6F6] text-[12px] placeholder:text-[#64768C]"
              />
            </div>
            <div class="relative">
              <input
                type="text"
                :placeholder="t.checkout.searchAddress"
                class="w-full h-11 ps-4 pe-10 rounded-full bg-[#F6F6F6] text-[12px] placeholder:text-[#64768C]"
              />
              <i
                class="ri-search-line absolute end-4 top-1/2 -translate-y-1/2 text-base text-[#64768C]"
              />
            </div>
            <input
              type="text"
              :placeholder="t.checkout.apartment"
              class="h-11 px-4 rounded-full bg-[#F6F6F6] text-[12px] placeholder:text-[#64768C]"
            />
            <div class="grid grid-cols-2 gap-3">
              <input
                type="text"
                :placeholder="t.checkout.city"
                class="h-11 px-4 rounded-full bg-[#F6F6F6] text-[12px] placeholder:text-[#64768C]"
              />
              <input
                type="text"
                :placeholder="t.checkout.postalCode"
                class="h-11 px-4 rounded-full bg-[#F6F6F6] text-[12px] placeholder:text-[#64768C]"
              />
            </div>
          </div>
          <label class="mt-4 flex items-center gap-2.5 cursor-pointer">
            <input
              v-model="saveInfo"
              type="checkbox"
              class="w-4 h-4 accent-[#EF7E20]"
            />
            <span class="text-[12px] text-[#091019]">{{
              t.checkout.saveInfo
            }}</span>
          </label>
          <label class="mt-2.5 flex items-center gap-2.5 cursor-pointer">
            <input
              v-model="sendNews"
              type="checkbox"
              class="w-4 h-4 accent-[#EF7E20]"
            />
            <span class="text-[12px] text-[#091019]">{{
              t.checkout.sendNews
            }}</span>
          </label>
        </template>

        <!-- Pick from branch selector -->
        <template v-if="deliveryMethod === 'branch'">
          <h2 class="m-0 mt-6 text-[15px] font-bold text-[#091019]">
            {{ t.checkout.delivery }}
          </h2>
          <p class="m-0 mt-2 text-[12px] text-[#091019]">
            {{ t.checkout.nationalAddressNote }}
          </p>
          <div class="mt-3 relative">
            <button
              class="w-full h-11 px-4 rounded-full border text-[12px] flex items-center gap-2 transition-colors"
              :class="
                selectedBranch
                  ? 'border-gray-200 text-[#091019]'
                  : 'border-[#FF3F3F] text-[#FF3F3F]'
              "
              @click="branchOpen = !branchOpen"
            >
              <span class="flex-1 text-start">{{
                selectedBranch || t.checkout.selectBranch
              }}</span>
              <i
                class="ri-arrow-down-s-line text-base text-[#64768C] transition-transform"
                :class="{ 'rotate-180': branchOpen }"
              />
            </button>
            <p
              v-if="!selectedBranch"
              class="m-0 mt-1.5 text-[11px] text-[#FF3F3F]"
            >
              {{ t.checkout.noBranchSelected }}
            </p>
            <div
              v-if="branchOpen"
              class="mt-2 border border-gray-200 rounded-[12px] overflow-hidden"
            >
              <label
                v-for="branch in branches"
                :key="branch.ar"
                class="flex items-center justify-between px-4 py-3 cursor-pointer border-b border-gray-100 last:border-0 hover:bg-[#F8F8F8] transition-colors"
                @click="
                  selectedBranch = locale === 'ar' ? branch.ar : branch.en;
                  branchOpen = false;
                "
              >
                <div class="flex items-center gap-2">
                  <i class="ri-map-pin-line text-[#EF7E20]" />
                  <span class="text-[13px] text-[#091019]">{{
                    locale === "ar" ? branch.ar : branch.en
                  }}</span>
                </div>
                <input
                  type="radio"
                  :value="locale === 'ar' ? branch.ar : branch.en"
                  v-model="selectedBranch"
                  class="w-4 h-4 accent-[#EF7E20]"
                  @click.stop
                />
              </label>
            </div>
          </div>
        </template>

        <h2 class="m-0 mt-6 text-[15px] font-bold text-[#091019]">
          {{ t.checkout.payment }}
        </h2>
        <p class="m-0 mt-1 text-[12px] text-[#64768C]">
          {{ t.checkout.secureNote }}
        </p>
        <div class="mt-3 border border-gray-200 rounded-[10px] overflow-hidden">
          <template v-for="(option, i) in paymentOptions" :key="option.key">
            <label
              class="flex items-center justify-between gap-3 px-4 py-3 cursor-pointer"
              :class="[
                paymentMethod === option.key
                  ? 'border border-[#091019] rounded-[8px] m-1'
                  : '',
                i < paymentOptions.length - 1 && paymentMethod !== option.key
                  ? 'border-b border-gray-100'
                  : '',
              ]"
            >
              <span class="flex items-center gap-2.5">
                <input
                  v-model="paymentMethod"
                  type="radio"
                  :value="option.key"
                  name="payment-d"
                  class="w-4 h-4 accent-[#EF7E20] shrink-0"
                />
                <span class="text-[13px] text-[#091019]">{{
                  option.label
                }}</span>
              </span>
              <span dir="ltr" class="flex items-center gap-1">
                <img
                  v-for="icon in option.icons"
                  :key="icon"
                  :src="icon"
                  alt=""
                  class="h-[16px] w-auto max-w-[30px] object-contain rounded-[3px]"
                />
              </span>
            </label>
            <p
              v-if="option.key === 'applepay' && paymentMethod === 'applepay'"
              class="m-0 px-4 py-2.5 bg-[#F6F6F6] text-[11px] text-[#64768C] border-b border-gray-100"
            >
              {{ t.checkout.applePayNote }}
            </p>
          </template>
        </div>

        <h2 class="m-0 mt-6 text-[15px] font-bold text-[#091019]">
          {{ t.checkout.billingAddress }}
        </h2>
        <div class="mt-3 border border-gray-200 rounded-[10px] overflow-hidden">
          <label
            class="flex items-center gap-2.5 px-4 py-3 cursor-pointer"
            :class="billing === 'same' ? 'bg-[#F6F6F6]' : ''"
          >
            <input
              v-model="billing"
              type="radio"
              value="same"
              name="billing-d"
              class="w-4 h-4 accent-[#EF7E20] shrink-0"
            />
            <span class="text-[13px] text-[#091019]">{{
              t.checkout.sameAddress
            }}</span>
          </label>
          <label
            class="flex items-center gap-2.5 px-4 py-3 cursor-pointer border-t border-gray-100"
            :class="billing === 'different' ? 'bg-[#F6F6F6]' : ''"
          >
            <input
              v-model="billing"
              type="radio"
              value="different"
              name="billing-d"
              class="w-4 h-4 accent-[#EF7E20] shrink-0"
            />
            <span class="text-[13px] text-[#091019]">{{
              t.checkout.differentAddress
            }}</span>
          </label>
        </div>
        <button
          class="mt-6 w-full h-12 bg-[#EF7E20] text-white text-[14px] font-semibold hover:opacity-95 transition-opacity"
          @click="router.push(localePath('/checkout/success'))"
        >
          {{ t.checkout.payNow }}
        </button>
      </div>

      <!-- Order summary (desktop) -->
      <div class="bg-white shadow-[0px_4px_20px_0px_#64646426] p-6">
        <label class="flex items-center gap-2 cursor-pointer">
          <input
            v-model="selectAll"
            type="checkbox"
            class="w-4 h-4 accent-[#EF7E20]"
          />
          <span class="text-[13px] font-semibold text-[#091019]">{{
            t.checkout.selectAll
          }}</span>
        </label>
        <div class="mt-3 flex flex-col gap-3">
          <div
            v-for="item in cartItems"
            :key="item.id"
            class="bg-[#F9F9F9] rounded-[16px] p-3"
          >
            <div class="flex items-start gap-2.5">
              <input
                v-model="item.selected"
                type="checkbox"
                class="w-4 h-4 accent-[#EF7E20] shrink-0 mt-1"
              />
              <img
                :src="item.product.image"
                :alt="item.product.name_ar"
                class="w-[52px] h-[64px] rounded-[8px] object-cover bg-white shrink-0"
              />
              <div class="min-w-0 flex-1">
                <p
                  class="m-0 text-[12px] font-semibold text-[#091019] leading-snug line-clamp-2"
                >
                  {{
                    locale === "ar"
                      ? item.product.name_ar
                      : item.product.name_en
                  }}
                </p>
                <p class="m-0 mt-0.5 text-[11px] text-gray-400">
                  {{ item.product.brand.name[locale] }}
                </p>
                <p class="m-0 mt-0.5">
                  <span dir="ltr" class="inline-flex items-center gap-1.5">
                    <span class="text-[13px] font-bold text-[#091019]"
                      >{{ item.price }} {{ currency }}</span
                    >
                    <span class="text-[11px] text-[#6F7B8B] line-through"
                      >{{ item.old_price }} {{ currency }}</span
                    >
                  </span>
                </p>
              </div>
            </div>
            <div
              class="mt-2.5 flex items-center gap-2 flex-wrap text-[11px] text-[#64768C]"
            >
              <span>{{ t.cart.quantity }}</span>
              <select
                v-model="item.quantity"
                class="h-7 px-1.5 rounded-[6px] border border-gray-200 bg-white text-[11px] text-[#091019]"
              >
                <option v-for="n in 5" :key="n" :value="n">{{ n }}</option>
              </select>
              <span>{{ t.cart.size }}</span>
              <select
                v-model="item.size"
                class="h-7 px-1.5 rounded-[6px] border border-gray-200 bg-white text-[11px] text-[#091019]"
              >
                <option v-for="s in item.product.sizes" :key="s" :value="s">
                  {{ s }}
                </option>
              </select>
              <span>{{ t.cart.color }}</span>
              <select
                v-model="item.color"
                class="h-7 px-1.5 rounded-[6px] border border-gray-200 bg-white text-[11px] text-[#091019]"
              >
                <option
                  v-for="c in item.product.colors"
                  :key="c.key"
                  :value="c.key"
                >
                  {{ c.name[locale] }}
                </option>
              </select>
              <button
                class="ms-auto flex items-center gap-1 text-[#FF3F3F]"
                @click="cartItems = cartItems.filter((i) => i.id !== item.id)"
              >
                <i class="ri-delete-bin-line text-sm" />{{ t.checkout.remove }}
              </button>
            </div>
          </div>
        </div>

        <div
          class="mt-4 h-12 flex items-stretch border border-gray-200 rounded-[8px] overflow-hidden bg-white"
        >
          <button
            class="shrink-0 px-6 bg-[#EF7E20] text-white text-[13px] font-semibold"
          >
            {{ t.checkout.addCoupon }}
          </button>
          <input
            v-model="coupon"
            type="text"
            :placeholder="t.checkout.couponPlaceholder"
            class="flex-1 min-w-0 px-4 border-0 bg-transparent text-[12px] placeholder:text-[#091019]"
          />
        </div>

        <p class="m-0 mt-4 text-[12px] font-semibold text-[#091019]">
          {{ t.checkout.freeShippingProgress }}
        </p>
        <div
          class="mt-2 h-[5px] rounded-full bg-[#E8E8E8] relative overflow-hidden"
        >
          <div
            class="absolute inset-y-0 start-0 w-[6%] rounded-full bg-[#10161E]"
          />
        </div>

        <div class="mt-4 flex flex-col gap-1.5">
          <div
            v-for="row in [
              t.checkout.subtotal,
              t.checkout.shippingLabel,
              t.checkout.total,
            ]"
            :key="row"
            class="flex items-center justify-between"
          >
            <span class="text-[13px] font-semibold text-[#091019]">{{
              row
            }}</span>
            <span dir="ltr" class="text-[13px] font-bold text-[#091019]"
              >57.49 {{ currency }}</span
            >
          </div>
          <p class="m-0 text-[11px] text-[#64768C]">{{ t.checkout.taxNote }}</p>
        </div>

        <div class="mt-4 grid grid-cols-2 gap-3">
          <button
            class="flex flex-col items-center justify-center gap-2 py-3 rounded-[16px] border border-[#EF7E20] bg-white"
          >
            <img
              src="/images/reward.gif"
              alt=""
              class="w-10 h-10 object-contain"
            />
            <span class="text-[13px] font-semibold text-[#EF7E20]">{{
              t.checkout.useReward
            }}</span>
            <span dir="ltr" class="text-[13px] font-bold text-[#EF7E20]"
              >20 {{ currency }}</span
            >
          </button>
          <button
            class="flex flex-col items-center justify-center gap-2 py-3 rounded-[16px] border border-[#EF7E20] bg-white"
          >
            <img
              src="/images/wallet.gif"
              alt=""
              class="w-10 h-10 object-contain"
            />
            <span class="text-[13px] font-semibold text-[#EF7E20]">{{
              t.checkout.useWallet
            }}</span>
            <span dir="ltr" class="text-[13px] font-bold text-[#EF7E20]"
              >50 {{ currency }}</span
            >
          </button>
        </div>
        <button
          class="mt-4 w-full h-12 bg-[#EF7E20] text-white text-[14px] font-semibold hover:opacity-95 transition-opacity"
          @click="router.push(localePath('/checkout/success'))"
        >
          {{ t.checkout.payNow }}
        </button>
      </div>
    </div>

    <!-- MOBILE -->
    <div class="lg:hidden bg-white px-4 py-4">
      <!-- Logo + payments (full-width white card with shadow) -->
      <div
        class="-mx-4 -mt-4 mb-4 bg-white shadow-[0px_4px_20px_0px_#64646426] flex flex-col items-center py-4 px-4"
      >
        <NuxtLink :to="localePath('/')">
          <img src="/images/brandLogo.png" alt="Podium" class="h-8 w-auto" />
        </NuxtLink>
        <div
          dir="ltr"
          class="mt-2.5 flex items-center gap-1.5 flex-wrap justify-center"
        >
          <img
            v-for="pay in headerPayments"
            :key="pay"
            :src="pay"
            alt=""
            class="h-[18px] w-auto max-w-[32px] object-contain rounded-[3px]"
          />
        </div>
      </div>

      <!-- Cart items -->
      <div class="mt-4">
        <label class="flex items-center gap-2 cursor-pointer">
          <input
            v-model="selectAll"
            type="checkbox"
            class="w-4 h-4 accent-[#EF7E20]"
          />
          <span class="text-[13px] font-semibold text-[#091019]">{{
            t.checkout.selectAll
          }}</span>
        </label>
        <div class="mt-3 flex flex-col gap-3">
          <div
            v-for="item in cartItems"
            :key="item.id"
            class="bg-[#F9F9F9] rounded-[16px] p-3"
          >
            <div class="flex items-start gap-2.5">
              <input
                v-model="item.selected"
                type="checkbox"
                class="w-4 h-4 accent-[#EF7E20] shrink-0 mt-1"
              />
              <img
                :src="item.product.image"
                :alt="item.product.name_ar"
                class="w-[52px] h-[64px] rounded-[8px] object-cover bg-white shrink-0"
              />
              <div class="min-w-0 flex-1">
                <p
                  class="m-0 text-[12px] font-semibold text-[#091019] leading-snug line-clamp-2"
                >
                  {{
                    locale === "ar"
                      ? item.product.name_ar
                      : item.product.name_en
                  }}
                </p>
                <p class="m-0 mt-0.5 text-[11px] text-gray-400">
                  {{ item.product.brand.name[locale] }}
                </p>
                <p class="m-0 mt-0.5">
                  <span dir="ltr" class="inline-flex items-center gap-1.5">
                    <span class="text-[13px] font-bold text-[#091019]"
                      >{{ item.price }} {{ currency }}</span
                    >
                    <span class="text-[11px] text-[#6F7B8B] line-through"
                      >{{ item.old_price }} {{ currency }}</span
                    >
                  </span>
                </p>
              </div>
            </div>
            <div
              class="mt-2.5 flex items-center gap-2 flex-wrap text-[11px] text-[#64768C]"
            >
              <span>{{ t.cart.quantity }}</span>
              <select
                v-model="item.quantity"
                class="h-7 px-1.5 rounded-[6px] border border-gray-200 bg-white text-[11px] text-[#091019]"
              >
                <option v-for="n in 5" :key="n" :value="n">{{ n }}</option>
              </select>
              <span>{{ t.cart.size }}</span>
              <select
                v-model="item.size"
                class="h-7 px-1.5 rounded-[6px] border border-gray-200 bg-white text-[11px] text-[#091019]"
              >
                <option v-for="s in item.product.sizes" :key="s" :value="s">
                  {{ s }}
                </option>
              </select>
              <span>{{ t.cart.color }}</span>
              <select
                v-model="item.color"
                class="h-7 px-1.5 rounded-[6px] border border-gray-200 bg-white text-[11px] text-[#091019]"
              >
                <option
                  v-for="c in item.product.colors"
                  :key="c.key"
                  :value="c.key"
                >
                  {{ c.name[locale] }}
                </option>
              </select>
              <button
                class="ms-auto flex items-center gap-1 text-[#FF3F3F]"
                @click="cartItems = cartItems.filter((i) => i.id !== item.id)"
              >
                <i class="ri-delete-bin-line text-sm" />{{ t.checkout.remove }}
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- Contact method -->
      <div class="mt-5 pt-5 border-t border-[#E8E8E8]">
        <template v-if="!isLoggedIn">
          <div class="flex items-center justify-between mb-3">
            <h2 class="m-0 text-[14px] font-bold text-[#091019]">
              {{ t.checkout.contactMethod }}
            </h2>
            <button
              class="text-[12px] text-[#091019] underline"
              @click="isLoginOpen = true"
            >
              {{ t.checkout.login }}
            </button>
          </div>
          <div class="flex gap-2">
            <input
              type="text"
              :placeholder="t.checkout.phonePlaceholder"
              class="flex-1 min-w-0 h-11 px-4 rounded-[10px] border border-[#091019] bg-white text-[13px] placeholder:text-gray-400"
            />
            <button
              class="shrink-0 h-11 px-3 rounded-[10px] border border-[#091019] bg-white flex items-center gap-1.5 text-[13px] text-[#091019]"
            >
              <span>🇸🇦</span><span dir="ltr">+965</span
              ><i class="ri-arrow-down-s-line text-base" />
            </button>
          </div>
        </template>
        <template v-else>
          <h2 class="m-0 text-[14px] font-bold text-[#091019]">
            {{ t.checkout.welcome }}
          </h2>
          <p class="m-0 mt-2 text-[12px] text-[#091019]">
            {{ t.checkout.deliverTo }}
          </p>
          <div class="mt-3 flex flex-col gap-2.5">
            <div
              v-for="addr in addresses"
              :key="addr.code"
              role="radio"
              tabindex="0"
              :aria-checked="selectedAddress === addr.code"
              class="bg-white border rounded-[8px] p-3 cursor-pointer focus:outline-none"
              :class="
                selectedAddress === addr.code
                  ? 'border-[#EF7E20]'
                  : 'border-gray-200'
              "
              @click="
                selectedAddress = addr.code;
                showNewAddressForm = false;
              "
              @keydown.space.prevent="
                selectedAddress = addr.code;
                showNewAddressForm = false;
              "
              @keydown.enter.prevent="
                selectedAddress = addr.code;
                showNewAddressForm = false;
              "
            >
              <div class="flex items-center justify-between gap-2">
                <span class="text-[11px] text-[#64768C]"
                  >{{ t.checkout.nationalAddress }}
                  <span dir="ltr">{{ addr.code }}</span></span
                >
                <button class="text-[#091019]" @click.stop>
                  <i class="ri-pencil-line text-base" />
                </button>
              </div>
              <p
                class="m-0 mt-1 flex items-center gap-1 text-[11px] font-semibold text-[#32B828]"
              >
                <i class="ri-map-pin-2-line text-sm" />{{ addr.type[locale] }}
              </p>
              <div class="mt-1.5 flex items-center gap-2">
                <input
                  v-model="selectedAddress"
                  type="radio"
                  :value="addr.code"
                  name="address-m"
                  class="w-4 h-4 accent-[#EF7E20] shrink-0 pointer-events-none"
                  tabindex="-1"
                  aria-hidden="true"
                />
                <span class="text-[11px] text-[#091019]">{{
                  addr.address[locale]
                }}</span>
              </div>
            </div>
          </div>
          <div class="mt-3 flex justify-end">
            <button
              class="border border-[#EF7E20] text-[#EF7E20] text-[12px] font-semibold px-4 py-1.5 rounded-[8px]"
              @click="showNewAddressForm = true"
            >
              {{ t.checkout.addNewAddress }}
            </button>
          </div>
        </template>
      </div>

      <!-- Delivery method cards -->
      <div class="mt-5 flex items-center justify-center gap-3">
        <button
          class="w-[130px] h-[90px] flex flex-col items-center justify-center gap-2 rounded-[24px] border transition-colors"
          :class="
            deliveryMethod === 'home'
              ? 'bg-[#EF7E20] border-[#EF7E20] text-white'
              : 'bg-[#F8F8F8] border-[#F0F0F0] text-[#686F77]'
          "
          @click="deliveryMethod = 'home'"
        >
          <i class="ri-home-line text-[24px]" />
          <span class="text-[12px] font-semibold">{{
            t.checkout.homeDelivery
          }}</span>
        </button>
        <button
          class="w-[130px] h-[90px] flex flex-col items-center justify-center gap-2 rounded-[24px] border transition-colors"
          :class="
            deliveryMethod === 'branch'
              ? 'bg-[#EF7E20] border-[#EF7E20] text-white'
              : 'bg-[#F8F8F8] border-[#F0F0F0] text-[#686F77]'
          "
          @click="deliveryMethod = 'branch'"
        >
          <i class="ri-bank-line text-[24px]" />
          <span class="text-[12px] font-semibold">{{
            t.checkout.pickFromBranch
          }}</span>
        </button>
      </div>

      <!-- Delivery form -->
      <template v-if="showDeliveryForm">
        <div class="mt-5 pt-5 border-t border-[#E8E8E8]">
          <h2 class="m-0 text-[14px] font-bold text-[#091019]">
            {{ t.checkout.delivery }}
          </h2>
          <p class="m-0 mt-2 text-[11px] text-[#091019]">
            {{ t.checkout.nationalAddressNote }}
          </p>
          <input
            type="text"
            :placeholder="t.checkout.countryRegion"
            class="mt-3 w-full h-11 px-4 rounded-full border border-[#FF3F3F] bg-white text-[13px] text-[#FF3F3F] placeholder:text-[#FF3F3F]"
          />
          <p class="m-0 mt-1.5 text-[11px] text-[#FF3F3F]">
            {{ t.checkout.nationalAddressError }}
          </p>
          <p
            class="m-0 mt-3 text-[12px] font-semibold text-[#091019] underline"
          >
            {{ t.checkout.howToGet }}
          </p>
          <div class="mt-3 flex flex-col gap-2.5">
            <div class="relative">
              <select
                class="w-full h-11 px-4 rounded-full bg-[#F6F6F6] text-[12px] text-[#64768C] appearance-none"
              >
                <option>{{ t.checkout.countryRegion }}</option>
              </select>
              <i
                class="ri-arrow-down-s-line absolute end-4 top-1/2 -translate-y-1/2 text-base text-[#64768C] pointer-events-none"
              />
            </div>
            <div class="grid grid-cols-2 gap-2.5">
              <input
                type="text"
                :placeholder="t.checkout.lastName"
                class="h-11 px-4 rounded-full bg-[#F6F6F6] text-[12px] placeholder:text-[#64768C]"
              />
              <input
                type="text"
                :placeholder="t.checkout.firstName"
                class="h-11 px-4 rounded-full bg-[#F6F6F6] text-[12px] placeholder:text-[#64768C]"
              />
            </div>
            <div class="relative">
              <input
                type="text"
                :placeholder="t.checkout.searchAddress"
                class="w-full h-11 ps-4 pe-10 rounded-full bg-[#F6F6F6] text-[12px] placeholder:text-[#64768C]"
              />
              <i
                class="ri-search-line absolute end-4 top-1/2 -translate-y-1/2 text-base text-[#64768C]"
              />
            </div>
            <input
              type="text"
              :placeholder="t.checkout.apartment"
              class="h-11 px-4 rounded-full bg-[#F6F6F6] text-[12px] placeholder:text-[#64768C]"
            />
            <div class="grid grid-cols-2 gap-2.5">
              <input
                type="text"
                :placeholder="t.checkout.city"
                class="h-11 px-4 rounded-full bg-[#F6F6F6] text-[12px] placeholder:text-[#64768C]"
              />
              <input
                type="text"
                :placeholder="t.checkout.postalCode"
                class="h-11 px-4 rounded-full bg-[#F6F6F6] text-[12px] placeholder:text-[#64768C]"
              />
            </div>
          </div>
          <label class="mt-3 flex items-center gap-2.5 cursor-pointer">
            <input
              v-model="saveInfo"
              type="checkbox"
              class="w-4 h-4 accent-[#EF7E20]"
            />
            <span class="text-[12px] text-[#091019]">{{
              t.checkout.saveInfo
            }}</span>
          </label>
          <label class="mt-2.5 flex items-center gap-2.5 cursor-pointer">
            <input
              v-model="sendNews"
              type="checkbox"
              class="w-4 h-4 accent-[#EF7E20]"
            />
            <span class="text-[12px] text-[#091019]">{{
              t.checkout.sendNews
            }}</span>
          </label>
        </div>
      </template>

      <!-- Pick from branch selector (mobile) -->
      <template v-if="deliveryMethod === 'branch'">
        <div class="mt-5 pt-5 border-t border-[#E8E8E8]">
          <h2 class="m-0 text-[14px] font-bold text-[#091019]">
            {{ t.checkout.delivery }}
          </h2>
          <p class="m-0 mt-2 text-[11px] text-[#091019]">
            {{ t.checkout.nationalAddressNote }}
          </p>
          <div class="mt-3 relative">
            <button
              class="w-full h-11 px-4 rounded-full border text-[12px] flex items-center gap-2 transition-colors"
              :class="
                selectedBranch
                  ? 'border-gray-200 text-[#091019]'
                  : 'border-[#FF3F3F] text-[#FF3F3F]'
              "
              @click="branchOpen = !branchOpen"
            >
              <span class="flex-1 text-start">{{
                selectedBranch || t.checkout.selectBranch
              }}</span>
              <i
                class="ri-arrow-down-s-line text-base text-[#64768C] transition-transform"
                :class="{ 'rotate-180': branchOpen }"
              />
            </button>
            <p
              v-if="!selectedBranch"
              class="m-0 mt-1.5 text-[11px] text-[#FF3F3F]"
            >
              {{ t.checkout.noBranchSelected }}
            </p>
            <div
              v-if="branchOpen"
              class="mt-2 border border-gray-200 rounded-[12px] overflow-hidden"
            >
              <label
                v-for="branch in branches"
                :key="branch.ar"
                class="flex items-center justify-between px-4 py-3 cursor-pointer border-b border-gray-100 last:border-0 hover:bg-[#F8F8F8] transition-colors"
                @click="
                  selectedBranch = locale === 'ar' ? branch.ar : branch.en;
                  branchOpen = false;
                "
              >
                <div class="flex items-center gap-2">
                  <i class="ri-map-pin-line text-[#EF7E20]" />
                  <span class="text-[13px] text-[#091019]">{{
                    locale === "ar" ? branch.ar : branch.en
                  }}</span>
                </div>
                <input
                  type="radio"
                  :value="locale === 'ar' ? branch.ar : branch.en"
                  v-model="selectedBranch"
                  class="w-4 h-4 accent-[#EF7E20]"
                  @click.stop
                />
              </label>
            </div>
          </div>
        </div>
      </template>

      <!-- Coupon -->
      <div
        class="mt-4 h-12 flex items-stretch border border-gray-200 rounded-[8px] overflow-hidden bg-white"
      >
        <button
          class="shrink-0 px-5 bg-[#EF7E20] text-white text-[13px] font-semibold"
        >
          {{ t.checkout.addCoupon }}
        </button>
        <input
          v-model="coupon"
          type="text"
          :placeholder="t.checkout.couponPlaceholder"
          class="flex-1 min-w-0 px-4 border-0 bg-transparent text-[12px] placeholder:text-[#091019]"
        />
      </div>

      <!-- Reward + Wallet cards -->
      <div class="mt-4 flex flex-col gap-3">
        <button
          class="w-full h-[102px] flex flex-col items-center justify-center gap-2 rounded-[8px] border border-[#EF7E20] bg-white"
        >
          <img
            src="/images/wallet.gif"
            alt=""
            class="w-10 h-10 object-contain"
          />
          <span class="text-[13px] font-semibold text-[#EF7E20]">{{
            t.checkout.useWallet
          }}</span>
          <span class="text-[13px] font-bold text-[#EF7E20]"
            >50 {{ currency }}</span
          >
        </button>
        <button
          class="w-full h-[102px] flex flex-col items-center justify-center gap-2 rounded-[8px] border border-[#EF7E20] bg-white"
        >
          <img
            src="/images/reward.gif"
            alt=""
            class="w-10 h-10 object-contain"
          />
          <span class="text-[13px] font-semibold text-[#EF7E20]">{{
            t.checkout.useReward
          }}</span>
          <span class="text-[13px] font-bold text-[#EF7E20]"
            >20 {{ currency }}</span
          >
        </button>
      </div>

    </div>

    <!-- Spacer outside white bg so dot texture shows below the page -->
    <div class="lg:hidden h-[200px]"></div>

    <!-- Mobile fixed bottom bar (riyaEcom style) -->
    <Teleport to="body">
      <div
        class="lg:hidden fixed bottom-[62px] inset-x-0 z-40 bg-white border-t border-[#E8E8E8] px-4 pt-3 pb-3 transition-transform duration-300 ease-out"
        :class="hideBottomBar ? 'translate-y-[62px]' : 'translate-y-0'"
      >
        <!-- Free shipping progress -->
        <p class="m-0 text-[11px] text-[#091019]">
          {{ t.checkout.freeShippingProgress }}
        </p>
        <div
          class="mt-1.5 h-[4px] rounded-full bg-[#E8E8E8] relative overflow-hidden mb-3"
        >
          <div
            class="absolute inset-y-0 start-0 w-[6%] rounded-full bg-[#EF7E20]"
          />
        </div>
        <!-- Totals -->
        <div class="flex flex-col gap-1">
          <div class="flex items-center justify-between">
            <span class="text-[12px] font-semibold text-[#091019]">{{
              t.checkout.subtotal
            }}</span>
            <span
              dir="ltr"
              class="text-[12px] font-bold text-[#091019]"
              >57.49 {{ currency }}</span
            >
          </div>
          <div class="flex items-center justify-between">
            <span class="text-[12px] font-semibold text-[#091019]">{{
              t.checkout.shippingLabel
            }}</span>
            <span
              dir="ltr"
              class="text-[12px] font-bold text-[#091019]"
              >57.49 {{ currency }}</span
            >
          </div>
          <div class="flex items-center justify-between">
            <span class="text-[12px] font-semibold text-[#091019]">{{
              t.checkout.total
            }}</span>
            <span
              dir="ltr"
              class="text-[12px] font-bold text-[#091019]"
              >57.49 {{ currency }}</span
            >
          </div>
          <p class="m-0 text-[10px] text-[#64768C]">{{ t.checkout.taxNote }}</p>
        </div>
        <!-- Pay Now -->
        <button
          class="mt-2.5 w-full h-11 rounded-[8px] bg-[#EF7E20] text-white text-[14px] font-semibold"
          @click="router.push(localePath('/checkout/success'))"
        >
          {{ t.checkout.payNow }}
        </button>
      </div>
    </Teleport>

    <CheckoutLoginModal
      :open="isLoginOpen"
      @close="isLoginOpen = false"
      @verified="onVerified"
    />
  </main>
</template>
