<script setup lang="ts">
const { locale, localePath } = useLocale();
const router = useRouter();

const strings = computed(() =>
  locale.value === "ar"
    ? {
        warning:
          "تحذير: إذا قمت بإلغاء طلب الإرجاع، فلن تتمكن من إعادة المنتج أو استرداد المبلغ.",
        orderDetailsTitle: "تفاصيل الطلب",
        orderNumber: "رقم الطلب",
        orderNumberValue: "#123456789",
        orderStatus: "حالة الطلب",
        orderStatusValue: "قيد المعالجة",
        subtotal: "المجموع الفرعي",
        subtotalBeforeTax: "المجموع الفرعي قبل الضريبة",
        vat: "ضريبة القيمة المضافة",
        shippingFees: "رسوم الشحن (شاملة ضريبة القيمة المضافة)",
        totalBeforeDiscount: "الإجمالي قبل الخصم",
        discount: "الخصم",
        totalAmount: "المبلغ الإجمالي:",
        price: "57.49 ريال",
        zero: "0",
        back: "عودة",
        confirmCancel: "تأكيد الإلغاء",
        cancelSuccessTitle: "تم إلغاء طلب الإرجاع بنجاح",
        cancelSuccessDescription:
          "استمر في استكشاف أفضل المنتجات والعروض واستمتع بتجربتك الفريدة",
        continueShopping: "تابع التسوق",
      }
    : {
        warning:
          "Warning: If you cancel the return request, you will not be able to return the product or refund the amount.",
        orderDetailsTitle: "Order Details",
        orderNumber: "Order Number",
        orderNumberValue: "#123456789",
        orderStatus: "Order Status",
        orderStatusValue: "Processing",
        subtotal: "Subtotal",
        subtotalBeforeTax: "Subtotal before tax",
        vat: "VAT",
        shippingFees: "Shipping fees (including VAT)",
        totalBeforeDiscount: "Total before discount",
        discount: "Discount",
        totalAmount: "Total Amount:",
        price: "57.49 SAR",
        zero: "0",
        back: "Back",
        confirmCancel: "Confirm Cancellation",
        cancelSuccessTitle: "Return request cancelled successfully",
        cancelSuccessDescription:
          "Continue exploring the best products and offers and enjoy your unique experience",
        continueShopping: "Continue Shopping",
      },
);

const goBack = () => router.push(localePath("/returns/review"));

const isSuccessOpen = ref(false);
const confirmCancel = () => {
  isSuccessOpen.value = true;
  document.body.style.overflow = "hidden";
};
const closeSuccess = () => {
  isSuccessOpen.value = false;
  document.body.style.overflow = "";
};
const continueShopping = () => {
  closeSuccess();
  router.push(localePath("/"));
};

onBeforeUnmount(() => {
  document.body.style.overflow = "";
});

const hideBottomBar = useState<boolean>("hideBottomBar", () => false);
</script>

<template>
  <main class="min-h-[80vh] pt-6 pb-[140px] lg:pb-6 px-4">
    <div class="max-w-[504px] mx-auto flex flex-col gap-6">
      <!-- Warning text -->
      <p
        class="m-0 text-[13px] lg:text-[16px] font-medium text-[#D4342A] leading-relaxed"
      >
        {{ strings.warning }}
      </p>

      <!-- Order Details Card -->
      <div class="bg-white shadow-[0px_4px_20px_0px_#64646426] p-6">
        <h3 class="m-0 mb-5 text-[16px] font-medium text-[#091019]">
          {{ strings.orderDetailsTitle }}
        </h3>

        <div class="flex flex-col gap-3">
          <div class="flex items-center justify-between gap-3">
            <span class="text-[14px] text-[#686F77]">{{
              strings.orderNumber
            }}</span>
            <span
              class="text-[14px] font-medium text-[#091019]"
              dir="ltr"
            >{{ strings.orderNumberValue }}</span>
          </div>
          <div class="flex items-center justify-between gap-3">
            <span class="text-[14px] text-[#686F77]">{{
              strings.orderStatus
            }}</span>
            <span class="text-[14px] font-medium text-[#C1B41C]">{{
              strings.orderStatusValue
            }}</span>
          </div>
          <div class="flex items-center justify-between gap-3">
            <span class="text-[14px] text-[#686F77]">{{
              strings.subtotal
            }}</span>
            <span class="text-[14px] font-medium text-[#091019]">{{
              strings.price
            }}</span>
          </div>
          <div class="flex items-center justify-between gap-3">
            <span class="text-[14px] text-[#686F77]">{{
              strings.subtotalBeforeTax
            }}</span>
            <span class="text-[14px] font-medium text-[#091019]">{{
              strings.price
            }}</span>
          </div>
          <div class="flex items-center justify-between gap-3">
            <span class="text-[14px] text-[#686F77]">{{ strings.vat }}</span>
            <span class="text-[14px] font-medium text-[#091019]">{{
              strings.price
            }}</span>
          </div>
          <div class="flex items-center justify-between gap-3">
            <span class="text-[14px] text-[#686F77]">{{
              strings.shippingFees
            }}</span>
            <span class="text-[14px] font-medium text-[#091019]">{{
              strings.zero
            }}</span>
          </div>
        </div>

        <div class="border-t border-[#E5E5E5] my-4" />

        <div class="flex flex-col gap-3">
          <div class="flex items-center justify-between gap-3">
            <span class="text-[14px] text-[#686F77]">{{
              strings.totalBeforeDiscount
            }}</span>
            <span class="text-[14px] font-medium text-[#091019]">{{
              strings.zero
            }}</span>
          </div>
          <div class="flex items-center justify-between gap-3">
            <span class="text-[14px] text-[#686F77]">{{
              strings.discount
            }}</span>
            <span class="text-[14px] font-medium text-[#091019]">{{
              strings.zero
            }}</span>
          </div>
        </div>

        <div class="border-t border-[#E5E5E5] my-4" />

        <div class="flex items-center justify-between gap-3">
          <span class="text-[14px] text-[#686F77]">{{
            strings.totalAmount
          }}</span>
          <span class="text-[14px] font-medium text-[#091019]">{{
            strings.price
          }}</span>
        </div>

        <!-- Buttons (desktop only) -->
        <div class="hidden lg:flex justify-end gap-3 mt-6">
          <button
            type="button"
            class="h-12 px-6 bg-white border border-[#EF7E20] text-[#EF7E20] text-[14px] hover:bg-[#FFF5EC] transition-colors"
            @click="goBack"
          >
            {{ strings.back }}
          </button>
          <button
            type="button"
            class="h-12 px-6 bg-[#EF7E20] text-white text-[14px] hover:opacity-90 transition-opacity"
            @click="confirmCancel"
          >
            {{ strings.confirmCancel }}
          </button>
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

    <!-- Cancellation Success Modal -->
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
          v-if="isSuccessOpen"
          class="fixed inset-0 bg-black/50 z-[100] flex items-center justify-center p-4"
          @click.self="closeSuccess"
        >
          <div
            class="bg-white w-[382px] h-[300px] flex flex-col items-center justify-center text-center px-6"
          >
            <img
              src="/images/party-popper.png"
              alt=""
              class="w-[80px] h-[80px] object-contain"
            />
            <h3
              class="m-0 mt-4 text-[16px] font-medium text-[#091019] text-center"
            >
              {{ strings.cancelSuccessTitle }}
            </h3>
            <p
              class="m-0 mt-3 text-[14px] font-normal text-[#686F77] text-center leading-relaxed"
            >
              {{ strings.cancelSuccessDescription }}
            </p>
            <button
              type="button"
              class="mt-5 h-12 px-10 bg-[#EF7E20] text-white text-[14px] hover:opacity-90 transition-opacity"
              @click="continueShopping"
            >
              {{ strings.continueShopping }}
            </button>
          </div>
        </div>
      </transition>
    </Teleport>
  </main>
</template>
