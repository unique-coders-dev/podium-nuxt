<script setup lang="ts">
const { locale, localePath } = useLocale();
const router = useRouter();

const openReview = () => {
  router.push(localePath("/returns/review"));
};

const strings = computed(() =>
  locale.value === "ar"
    ? {
        summary: "ملخص الإرجاع",
        productPrice: "سعر المنتج",
        priceValue: "١٤٠ ريال سعودي",
        manageReturn: "إدارة الإرجاع الخاص بك",
        cancelReturn: "إلغاء عملية الإرجاع",
        viewOrderDetails: "عرض تفاصيل الطلب",
        writeReview: "كتابة مراجعة للمنتج",
        reviewOrder: "مراجعة الطلب",
        returnStarted: "بدء عملية الإرجاع",
        returnDate: "الخميس، ٢٣ فبراير",
        deliveredToExpress: "تم تسليم الطلب إلى البريد السريع",
        deliveredToShipping: "تم تسليم الطلب إلى مركز الشحن",
        orderReceived: "تم استلام الطلب",
        refundBalance: "رصيد الاسترداد",
      }
    : {
        summary: "Return Summary",
        productPrice: "Product Price",
        priceValue: "140 SAR",
        manageReturn: "Manage Your Return",
        cancelReturn: "Cancel return process",
        viewOrderDetails: "View order details",
        writeReview: "Write a product review",
        reviewOrder: "Review Order",
        returnStarted: "Return process started",
        returnDate: "Thursday, 23 February",
        deliveredToExpress: "Order delivered to express mail",
        deliveredToShipping: "Order delivered to shipping center",
        orderReceived: "Order received",
        refundBalance: "Refund balance",
      },
);
</script>

<template>
  <main class="min-h-[80vh] lg:py-6">
    <!-- ═══════════════════════════════════════
         MOBILE LAYOUT
    ═══════════════════════════════════════ -->
    <div class="lg:hidden flex flex-col gap-4 px-4 py-4">
      <!-- Horizontal timeline card -->
      <div class="bg-white p-4">
        <div class="relative flex items-center justify-between">
          <!-- Background connecting line -->
          <div
            class="absolute top-1/2 inset-x-5 h-px bg-[#E5E5E5] -translate-y-1/2 z-0"
          />
          <!-- Step 1: completed (green) -->
          <div
            class="relative z-10 w-[22px] h-[22px] rounded-full bg-[#32B828] flex items-center justify-center"
          >
            <i class="ri-check-line text-white text-[14px]"></i>
          </div>
          <!-- Step 2 -->
          <img
            src="/images/i3.svg"
            alt=""
            class="relative z-10 w-[22px] h-[22px]"
          />
          <!-- Step 3 -->
          <img
            src="/images/i1.svg"
            alt=""
            class="relative z-10 w-[22px] h-[22px]"
          />
          <!-- Step 4 -->
          <img
            src="/images/i1.svg"
            alt=""
            class="relative z-10 w-[22px] h-[22px]"
          />
          <!-- Step 5 -->
          <img
            src="/images/i2.svg"
            alt=""
            class="relative z-10 w-[22px] h-[22px]"
          />
        </div>
      </div>

      <!-- Summary card -->
      <div class="bg-white p-4">
        <h3 class="m-0 text-[16px] font-normal text-[#091019]">
          {{ strings.summary }}
        </h3>
        <div class="mt-5 flex items-center justify-between">
          <span class="text-[14px] text-[#686F77]">{{
            strings.productPrice
          }}</span>
          <span class="text-[14px] text-[#091019]">{{
            strings.priceValue
          }}</span>
        </div>
      </div>

      <!-- Manage Return card -->
      <div class="bg-white p-4">
        <h3 class="m-0 text-[16px] font-normal text-[#091019]">
          {{ strings.manageReturn }}
        </h3>
        <ul class="m-0 mt-4 flex flex-col gap-3 list-none p-0">
          <li>
            <a
              href="#"
              class="text-[14px] text-[#686F77] hover:text-[#091019] transition-colors"
            >
              {{ strings.cancelReturn }}
            </a>
          </li>
          <li>
            <a
              href="#"
              class="text-[14px] text-[#686F77] hover:text-[#091019] transition-colors"
            >
              {{ strings.viewOrderDetails }}
            </a>
          </li>
          <li>
            <a
              href="#"
              class="text-[14px] text-[#686F77] hover:text-[#091019] transition-colors"
            >
              {{ strings.writeReview }}
            </a>
          </li>
        </ul>
      </div>

      <!-- Review Order button - full width -->
      <button
        type="button"
        class="w-full h-12 bg-[#EF7E20] text-white text-[14px] hover:opacity-90 transition-opacity"
        @click="openReview"
      >
        {{ strings.reviewOrder }}
      </button>
    </div>

    <!-- ═══════════════════════════════════════
         DESKTOP LAYOUT
    ═══════════════════════════════════════ -->
    <div class="hidden lg:block px-4">
      <div class="max-w-[760px] mx-auto grid grid-cols-2 gap-4 items-start">
        <!-- Timeline column (start side: right in RTL, left in LTR) -->
        <div class="bg-white p-5 h-[792px]">
          <div class="relative h-full">
            <!-- Vertical connecting line -->
            <div
              class="absolute top-[11px] bottom-[11px] w-px bg-[#E5E5E5] start-[10px]"
            />
            <!-- Steps evenly distributed across full height -->
            <div class="relative h-full flex flex-col justify-between">
              <!-- Step 1: completed (orange) -->
              <div class="flex items-start gap-3">
                <div
                  class="w-[22px] h-[22px] flex-shrink-0 z-10 rounded-full bg-[#EF7E20] flex items-center justify-center"
                >
                  <i class="ri-check-line text-white text-[14px]" />
                </div>
                <div class="flex-1 min-w-0">
                  <p class="m-0 text-[16px] text-[#091019]">
                    {{ strings.returnStarted }}
                  </p>
                  <p class="m-0 text-[14px] text-[#686F77] mt-1">
                    {{ strings.returnDate }}
                  </p>
                </div>
              </div>
              <!-- Step 2 -->
              <div class="flex items-start gap-3">
                <img
                  src="/images/i3.svg"
                  alt=""
                  class="w-[22px] h-[22px] flex-shrink-0 z-10"
                />
                <div class="flex-1 min-w-0">
                  <p class="m-0 text-[14px] text-[#686F77]">
                    {{ strings.deliveredToExpress }}
                  </p>
                </div>
              </div>
              <!-- Step 3 -->
              <div class="flex items-start gap-3">
                <img
                  src="/images/i2.svg"
                  alt=""
                  class="w-[22px] h-[22px] flex-shrink-0 z-10"
                />
                <div class="flex-1 min-w-0">
                  <p class="m-0 text-[14px] text-[#686F77]">
                    {{ strings.deliveredToShipping }}
                  </p>
                </div>
              </div>
              <!-- Step 4 -->
              <div class="flex items-start gap-3">
                <img
                  src="/images/i3.svg"
                  alt=""
                  class="w-[22px] h-[22px] flex-shrink-0 z-10"
                />
                <div class="flex-1 min-w-0">
                  <p class="m-0 text-[14px] text-[#686F77]">
                    {{ strings.orderReceived }}
                  </p>
                </div>
              </div>
              <!-- Step 5 -->
              <div class="flex items-start gap-3">
                <img
                  src="/images/i2.svg"
                  alt=""
                  class="w-[22px] h-[22px] flex-shrink-0 z-10"
                />
                <div class="flex-1 min-w-0">
                  <p class="m-0 text-[14px] text-[#686F77]">
                    {{ strings.refundBalance }}
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Summary column (end side: left in RTL, right in LTR) -->
        <div class="flex flex-col gap-4">
          <!-- Summary card: 112px -->
          <div class="bg-white p-4 h-[112px]">
            <h3 class="m-0 text-[16px] font-normal text-[#091019]">
              {{ strings.summary }}
            </h3>
            <div class="mt-5 flex items-center justify-between">
              <span class="text-[14px] text-[#686F77]">{{
                strings.productPrice
              }}</span>
              <span class="text-[14px] text-[#091019]">{{
                strings.priceValue
              }}</span>
            </div>
          </div>

          <!-- Manage card: 185px -->
          <div class="bg-white p-4 h-[185px]">
            <h3 class="m-0 text-[16px] font-normal text-[#091019]">
              {{ strings.manageReturn }}
            </h3>
            <ul class="m-0 mt-4 flex flex-col gap-3 list-none p-0">
              <li>
                <a
                  href="#"
                  class="text-[14px] text-[#686F77] hover:text-[#091019] transition-colors"
                >
                  {{ strings.cancelReturn }}
                </a>
              </li>
              <li>
                <a
                  href="#"
                  class="text-[14px] text-[#686F77] hover:text-[#091019] transition-colors"
                >
                  {{ strings.viewOrderDetails }}
                </a>
              </li>
              <li>
                <a
                  href="#"
                  class="text-[14px] text-[#686F77] hover:text-[#091019] transition-colors"
                >
                  {{ strings.writeReview }}
                </a>
              </li>
            </ul>
          </div>

          <!-- Review order button -->
          <button
            type="button"
            class="h-12 bg-[#EF7E20] text-white text-[14px] hover:opacity-90 transition-opacity"
            @click="openReview"
          >
            {{ strings.reviewOrder }}
          </button>
        </div>
      </div>
    </div>
  </main>
</template>
