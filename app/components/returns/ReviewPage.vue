<script setup lang="ts">
const { locale, localePath } = useLocale();
const router = useRouter();

const strings = computed(() =>
  locale.value === "ar"
    ? {
        productDetailsTitle: "تفاصيل المنتج",
        returnReasonsTitle: "سبب الإرجاع",
        orderDetailsTitle: "تفاصيل الطلب",
        orderNumber: "رقم الطلب",
        orderNumberValue: "#123456789",
        purchaseDate: "تاريخ الشراء",
        purchaseDateValue: "23 فبراير 2024، 08:00 مساءً",
        productNameLabel: "اسم المنتج",
        productNameValue: "قميص رجالي بأكمام طويلة مطبوع بقصة عادية...",
        orderStatusLabel: "حالة الطلب",
        orderStatusValue: "قيد المعالجة",
        returnOptionsTitle: "خيارات إرجاع المنتج",
        walletBalance: "رصيد المحفظة",
        bankAccountBalance: "رصيد الحساب البنكي",
        shippingMethodTitle: "طريقة الشحن والإرجاع",
        returnToStore: "إرجاع المنتج إلى المتجر",
        shippingCompany: "شركة الشحن",
        contactInfoTitle: "معلومات الاتصال",
        phoneNumber: "+966 123 456 789 10",
        email: "Mostafa.95@gmail.com",
        back: "عودة",
        confirmCancel: "تأكيد الإلغاء",
        qty: "الكمية",
        currency: "ريال سعودي",
        productName: "قميص رجالي بأكمام طويلة مطبوع بقصة عادية وتفاصيل جيب",
        selectedReasons: [
          "المقاس غير مناسب",
          "اللون أو التصميم يختلف عن الصور",
        ],
      }
    : {
        productDetailsTitle: "Product Details",
        returnReasonsTitle: "Return Reason",
        orderDetailsTitle: "Order Details",
        orderNumber: "Order Number",
        orderNumberValue: "#123456789",
        purchaseDate: "Purchase Date",
        purchaseDateValue: "23 February 2024, 08:00 PM",
        productNameLabel: "Product Name",
        productNameValue: "Men's long-sleeve printed shirt with regular fit...",
        orderStatusLabel: "Order Status",
        orderStatusValue: "Processing",
        returnOptionsTitle: "Product Return Options",
        walletBalance: "Wallet Balance",
        bankAccountBalance: "Bank Account Balance",
        shippingMethodTitle: "Shipping and Return Method",
        returnToStore: "Return product to store",
        shippingCompany: "Shipping Company",
        contactInfoTitle: "Contact Information",
        phoneNumber: "+966 123 456 789 10",
        email: "Mostafa.95@gmail.com",
        back: "Back",
        confirmCancel: "Confirm Cancellation",
        qty: "Quantity",
        currency: "SAR",
        productName:
          "Men's long-sleeve printed shirt with regular fit and pocket details",
        selectedReasons: [
          "Size not suitable",
          "Color or design differs from images",
        ],
      },
);

const products = ref([
  { id: 1, image: "/images/p4.png", price: 200, quantity: 1, selected: true },
  { id: 2, image: "/images/p4.png", price: 200, quantity: 1, selected: false },
]);

const returnOption = ref<"wallet" | "bank">("bank");
const shippingMethod = ref<"store" | "company">("company");

const goBack = () => router.push(localePath("/returns/success"));
const confirmCancel = () => router.push(localePath("/returns/cancel"));

const hideBottomBar = useState<boolean>("hideBottomBar", () => false);
</script>

<template>
  <main class="min-h-[80vh] pt-6 pb-[140px] lg:pb-6 px-4">
    <div
      class="max-w-[1100px] mx-auto grid grid-cols-1 lg:grid-cols-2 gap-4 lg:gap-5 items-start"
    >
      <!-- Start column (right in RTL): Product Details + Return Reasons + buttons -->
      <div class="flex flex-col gap-4">
        <!-- Product Details Card -->
        <div class="bg-white p-4">
          <h3 class="m-0 text-[16px] font-normal text-[#091019] mb-4">
            {{ strings.productDetailsTitle }}
          </h3>
          <div class="flex flex-col gap-3">
            <label
              v-for="p in products"
              :key="p.id"
              class="flex items-center gap-3 cursor-pointer"
            >
              <input v-model="p.selected" type="checkbox" class="chk" />
              <img
                :src="p.image"
                :alt="strings.productName"
                class="w-[100px] h-[100px] rounded-[8px] object-cover bg-[#F8F8F8] shrink-0"
              />
              <div class="flex-1 min-w-0 flex flex-col gap-1">
                <p
                  class="m-0 text-[14px] text-[#686F77] leading-snug line-clamp-2"
                >
                  {{ strings.productName }}
                </p>
                <p class="m-0 text-[14px] text-[#686F77]">
                  {{ p.price }} {{ strings.currency }}
                </p>
                <p class="m-0 text-[14px] text-[#686F77]">
                  {{ strings.qty }}: {{ p.quantity }}
                </p>
              </div>
            </label>
          </div>
        </div>

        <!-- Return Reasons Card -->
        <div class="bg-white p-4">
          <h3 class="m-0 text-[16px] font-normal text-[#091019] mb-3">
            {{ strings.returnReasonsTitle }}
          </h3>
          <ul class="m-0 p-0 list-none flex flex-col gap-2">
            <li
              v-for="reason in strings.selectedReasons"
              :key="reason"
              class="flex items-start gap-2"
            >
              <span class="w-1 h-1 rounded-full bg-[#686F77] mt-2.5 shrink-0" />
              <span class="text-[14px] text-[#686F77]">{{ reason }}</span>
            </li>
          </ul>
        </div>

        <!-- Action buttons (desktop only) -->
        <div class="hidden lg:flex gap-3 mt-1">
          <button
            type="button"
            class="h-12 px-8 bg-[#EF7E20] text-white text-[14px] hover:opacity-90 transition-opacity"
            @click="confirmCancel"
          >
            {{ strings.confirmCancel }}
          </button>
          <button
            type="button"
            class="h-12 px-8 bg-white border border-[#EF7E20] text-[#EF7E20] text-[14px] hover:bg-[#FFF5EC] transition-colors"
            @click="goBack"
          >
            {{ strings.back }}
          </button>
        </div>
      </div>

      <!-- End column (left in RTL): Order Details + Return Options + Shipping + Contact -->
      <div class="flex flex-col gap-4">
        <!-- Order Details Card -->
        <div class="bg-white p-4">
          <h3 class="m-0 text-[16px] font-normal text-[#091019] mb-4">
            {{ strings.orderDetailsTitle }}
          </h3>
          <div class="flex flex-col gap-3">
            <div class="flex items-start gap-13">
              <span class="text-[14px] text-[#686F77] shrink-0">{{
                strings.orderNumber
              }}</span>
              <span class="text-[14px] text-[#091019] text-start flex-1">{{
                strings.orderNumberValue
              }}</span>
            </div>
            <div class="flex items-start gap-13">
              <span class="text-[14px] text-[#686F77] shrink-0">{{
                strings.purchaseDate
              }}</span>
              <span class="text-[14px] text-[#091019] text-start flex-1">{{
                strings.purchaseDateValue
              }}</span>
            </div>
            <div class="flex items-start gap-13">
              <span class="text-[14px] text-[#686F77] shrink-0">{{
                strings.productNameLabel
              }}</span>
              <span class="text-[14px] text-[#091019] text-start flex-1">{{
                strings.productNameValue
              }}</span>
            </div>
            <div class="flex items-start gap-13">
              <span class="text-[14px] text-[#686F77] shrink-0">{{
                strings.orderStatusLabel
              }}</span>
              <span class="text-[14px] text-[#C1B41C] text-start flex-1">{{
                strings.orderStatusValue
              }}</span>
            </div>
          </div>
        </div>

        <!-- Return Options Card -->
        <div class="bg-white p-4">
          <h3 class="m-0 text-[16px] font-normal text-[#091019] mb-3">
            {{ strings.returnOptionsTitle }}
          </h3>
          <div class="flex flex-col gap-1">
            <label class="flex items-center gap-3 py-2 cursor-pointer">
              <input
                v-model="returnOption"
                type="radio"
                value="wallet"
                class="radio"
              />
              <span class="text-[14px] text-[#686F77]">{{
                strings.walletBalance
              }}</span>
            </label>
            <label class="flex items-center gap-3 py-2 cursor-pointer">
              <input
                v-model="returnOption"
                type="radio"
                value="bank"
                class="radio"
              />
              <span class="text-[14px] text-[#686F77]">{{
                strings.bankAccountBalance
              }}</span>
            </label>
          </div>
        </div>

        <!-- Shipping Method Card -->
        <div class="bg-white p-4">
          <h3 class="m-0 text-[16px] font-normal text-[#091019] mb-3">
            {{ strings.shippingMethodTitle }}
          </h3>
          <div class="flex flex-col gap-1">
            <label class="flex items-center gap-3 py-2 cursor-pointer">
              <input
                v-model="shippingMethod"
                type="radio"
                value="store"
                class="radio"
              />
              <span class="text-[14px] text-[#686F77]">{{
                strings.returnToStore
              }}</span>
            </label>
            <label class="flex items-center gap-3 py-2 cursor-pointer">
              <input
                v-model="shippingMethod"
                type="radio"
                value="company"
                class="radio"
              />
              <span class="text-[14px] text-[#686F77]">{{
                strings.shippingCompany
              }}</span>
            </label>
          </div>
        </div>

        <!-- Contact Info Card -->
        <div class="bg-white p-4">
          <h3 class="m-0 text-[16px] font-normal text-[#091019] mb-4">
            {{ strings.contactInfoTitle }}
          </h3>
          <div class="flex flex-col gap-3">
            <div class="flex items-center gap-3">
              <i class="ri-phone-line text-[18px] text-[#686F77]" />
              <span class="text-[14px] text-[#686F77]" dir="ltr">{{
                strings.phoneNumber
              }}</span>
            </div>
            <div class="flex items-center gap-3">
              <i class="ri-mail-line text-[18px] text-[#686F77]" />
              <span class="text-[14px] text-[#686F77]">{{
                strings.email
              }}</span>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Mobile fixed bottom action buttons -->
    <Teleport to="body">
      <div
        class="lg:hidden fixed bottom-[62px] inset-x-0 z-40 bg-white border-t border-[#E8E8E8] px-3 py-3 flex gap-3 transition-transform duration-300 ease-out"
        :class="hideBottomBar ? 'translate-y-[62px]' : 'translate-y-0'"
      >
        <button
          type="button"
          class="flex-1 h-9 bg-[#EF7E20] text-white text-[14px] hover:opacity-90 transition-opacity"
          @click="confirmCancel"
        >
          {{ strings.confirmCancel }}
        </button>
        <button
          type="button"
          class="flex-1 h-9 bg-white border border-[#EF7E20] text-[#EF7E20] text-[14px] hover:bg-[#FFF5EC] transition-colors"
          @click="goBack"
        >
          {{ strings.back }}
        </button>
      </div>
    </Teleport>
  </main>
</template>

<style scoped>
input[type="checkbox"].chk {
  appearance: none;
  -webkit-appearance: none;
  width: 20px;
  height: 20px;
  border: 1px solid #d5d5d5;
  border-radius: 4px;
  background-color: #fff;
  cursor: pointer;
  position: relative;
  flex-shrink: 0;
  transition:
    background-color 0.15s,
    border-color 0.15s;
}

input[type="checkbox"].chk:checked {
  background-color: #ef7e20;
  border-color: #ef7e20;
}

input[type="checkbox"].chk:checked::after {
  content: "";
  position: absolute;
  left: 50%;
  top: 45%;
  width: 5px;
  height: 9px;
  border: solid #fff;
  border-width: 0 2px 2px 0;
  transform: translate(-50%, -50%) rotate(45deg);
}

input[type="radio"].radio {
  appearance: none;
  -webkit-appearance: none;
  width: 20px;
  height: 20px;
  border: 1px solid #d5d5d5;
  border-radius: 50%;
  background-color: #fff;
  cursor: pointer;
  position: relative;
  flex-shrink: 0;
  transition: border-color 0.15s;
}

input[type="radio"].radio:checked {
  border-color: #ef7e20;
}

input[type="radio"].radio:checked::after {
  content: "";
  position: absolute;
  top: 50%;
  left: 50%;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background-color: #ef7e20;
  transform: translate(-50%, -50%);
}
</style>
