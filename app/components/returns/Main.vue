<script setup lang="ts">
const { locale, localePath } = useLocale();
const router = useRouter();

const strings = computed(() =>
  locale.value === "ar"
    ? {
        pickProductTitle: "اختر المنتج",
        returnReasonTitle: "سبب الإرجاع",
        refundMethodTitle: "طريقة الاسترداد",
        uploadFileTitle: "رفع ملف أو صورة",
        qty: "الكمية",
        currency: "ريال",
        confirm: "تأكيد",
        submit: "إرسال",
        orderTracking: "مسار الطلب",
        dragToUpload: "اسحب الملف للرفع",
        bankAccount: "حساب بنكي",
        wallet: "المحفظة",
        productName: "قميص رجالي بنقوش بأكمام طويلة، مقاس عادي، وتفاصيل الجيب",
        reasonModalTitle: "سبب الاسترجاع",
        reasonPlaceholder: "اكتب سبب الاسترجاع",
        reasons: [
          "المقاس غير مناسب",
          "اللون أو التصميم يختلف عن الصور",
          "الجودة لا تلبي التوقعات",
          "عيوب أو تلف في المنتج",
          "استلمت منتجاً خاطئاً",
          "الشعور بعدم الراحة",
          "تغير في الاحتياجات",
          "سبب آخر",
        ],
      }
    : {
        pickProductTitle: "Select Product",
        returnReasonTitle: "Return Reason",
        refundMethodTitle: "Refund Method",
        uploadFileTitle: "Upload File or Image",
        qty: "Quantity",
        currency: "SAR",
        confirm: "Confirm",
        submit: "Submit",
        orderTracking: "Order Tracking",
        dragToUpload: "Drag file to upload",
        bankAccount: "Bank Account",
        wallet: "Wallet",
        productName:
          "Men's shirt with patterned long sleeves, regular fit, and pocket details",
        reasonModalTitle: "Return Reason",
        reasonPlaceholder: "Write the return reason",
        reasons: [
          "Size not suitable",
          "Color or design differs from images",
          "Quality does not meet expectations",
          "Defects or damage in the product",
          "Received the wrong product",
          "Feeling of discomfort",
          "Changed needs",
          "Other reason",
        ],
      },
);

const products = ref([
  { id: 1, image: "/images/p4.png", price: 200, quantity: 1, selected: true },
  { id: 2, image: "/images/p4.png", price: 200, quantity: 1, selected: false },
]);

const selectedReason = ref<number>(0);
const refundMethod = ref<"bank" | "wallet">("bank");

const accordions = ref({
  reason: true,
  method: true,
  upload: true,
});

const toggleAccordion = (key: "reason" | "method" | "upload") => {
  accordions.value[key] = !accordions.value[key];
};

const submitReturn = () => {
  router.push(localePath("/returns/success"));
};

const isReasonModalOpen = ref(false);
const reasonText = ref("");

const openReasonModal = () => {
  isReasonModalOpen.value = true;
  if (import.meta.client) document.body.style.overflow = "hidden";
};
const closeReasonModal = () => {
  isReasonModalOpen.value = false;
  if (import.meta.client) document.body.style.overflow = "";
};
const confirmReason = () => {
  closeReasonModal();
};

onBeforeUnmount(() => {
  if (import.meta.client) document.body.style.overflow = "";
});
</script>

<template>
  <main class="min-h-[80vh] py-6 px-4">
    <div class="max-w-[562px] mx-auto flex flex-col gap-4">
      <!-- 1. Pick Product -->
      <section class="bg-white p-4">
        <h2 class="m-0 mb-4 text-[14px] font-normal text-[#091019]">
          1- {{ strings.pickProductTitle }}
        </h2>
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
                class="m-0 text-[13px] text-[#686F77] leading-snug line-clamp-2"
              >
                {{ strings.productName }}
              </p>
              <p class="m-0 text-[13px] font-bold text-[#686F77]">
                {{ p.price }} {{ strings.currency }}
              </p>
              <p class="m-0 text-[12px] text-[#686F77]">
                {{ strings.qty }}: {{ p.quantity }}
              </p>
            </div>
          </label>
        </div>
      </section>

      <!-- 2. Return Reason Accordion -->
      <section class="bg-white overflow-hidden">
        <button
          type="button"
          class="w-full flex items-center justify-between bg-[#E5E5E5] px-4 py-3"
          @click="toggleAccordion('reason')"
        >
          <span class="text-[14px] font-normal text-[#091019]">
            2- {{ strings.returnReasonTitle }}
          </span>
          <i
            class="ri-arrow-up-s-line text-[20px] text-[#686F77] transition-transform"
            :class="{ 'rotate-180': !accordions.reason }"
          />
        </button>
        <div v-show="accordions.reason" class="px-4 py-3 flex flex-col gap-1">
          <label
            v-for="(reason, idx) in strings.reasons"
            :key="idx"
            class="flex items-center gap-3 py-1.5 cursor-pointer"
          >
            <input
              type="checkbox"
              :checked="selectedReason === idx"
              class="chk"
              @change="selectedReason = idx"
            />
            <span class="text-[13px] text-[#686F77]">{{ reason }}</span>
          </label>
          <div class="flex justify-end mt-3">
            <button
              type="button"
              class="bg-[#EF7E20] text-white text-[13px] font-bold px-8 py-2 hover:opacity-90 transition-opacity"
              @click="openReasonModal"
            >
              {{ strings.confirm }}
            </button>
          </div>
        </div>
      </section>

      <!-- 3. Refund Method Accordion -->
      <section class="bg-white overflow-hidden">
        <button
          type="button"
          class="w-full flex items-center justify-between bg-[#E5E5E5] px-4 py-3"
          @click="toggleAccordion('method')"
        >
          <span class="text-[14px] font-normal text-[#091019]">
            3- {{ strings.refundMethodTitle }}
          </span>
          <i
            class="ri-arrow-up-s-line text-[20px] text-[#686F77] transition-transform"
            :class="{ 'rotate-180': !accordions.method }"
          />
        </button>
        <div v-show="accordions.method" class="px-4 py-3 flex flex-col gap-1">
          <label
            class="flex items-center justify-between gap-3 py-2 cursor-pointer"
          >
            <span class="flex items-center gap-2 text-[13px] text-[#686F77]">
              <img
                src="/images/pay1.png"
                alt="VISA"
                class="h-[16px] object-contain"
              />
              <span>{{ strings.bankAccount }}</span>
            </span>
            <input
              type="checkbox"
              :checked="refundMethod === 'bank'"
              class="chk"
              @change="refundMethod = 'bank'"
            />
          </label>
          <label
            class="flex items-center justify-between gap-3 py-2 cursor-pointer"
          >
            <span class="flex items-center gap-2 text-[13px] text-[#686F77]">
              <i class="ri-wallet-3-line text-[18px] text-[#686F77]" />
              <span>{{ strings.wallet }}</span>
            </span>
            <input
              type="checkbox"
              :checked="refundMethod === 'wallet'"
              class="chk"
              @change="refundMethod = 'wallet'"
            />
          </label>
        </div>
      </section>

      <!-- 4. Upload File Accordion -->
      <section class="bg-white overflow-hidden">
        <button
          type="button"
          class="w-full flex items-center justify-between bg-[#E5E5E5] px-4 py-3"
          @click="toggleAccordion('upload')"
        >
          <span class="text-[14px] font-normal text-[#091019]">
            4- {{ strings.uploadFileTitle }}
          </span>
          <i
            class="ri-arrow-up-s-line text-[20px] text-[#686F77] transition-transform"
            :class="{ 'rotate-180': !accordions.upload }"
          />
        </button>
        <div v-show="accordions.upload" class="px-4 py-4">
          <div
            class="border-2 border-dashed border-[#EF7E20] rounded-[8px] h-[284px] flex flex-col items-center justify-center gap-2"
          >
            <i class="ri-upload-2-line text-[28px] text-[#EF7E20]" />
            <p class="m-0 text-[12px] text-[#686F77]">
              {{ strings.dragToUpload }}
            </p>
          </div>
        </div>
      </section>

      <!-- Bottom Buttons -->
      <div class="grid grid-cols-2 gap-3 mt-1">
        <button
          type="button"
          class="h-12 bg-[#EF7E20] text-white text-[14px] hover:opacity-90 transition-opacity"
          @click="submitReturn"
        >
          {{ strings.submit }}
        </button>
        <button
          type="button"
          class="h-12 bg-white border border-[#EF7E20] text-[#EF7E20] text-[14px] hover:bg-[#FFF5EC] transition-colors"
        >
          {{ strings.orderTracking }}
        </button>
      </div>
    </div>

    <!-- Reason text modal -->
    <Teleport to="body">
      <Transition
        enter-active-class="transition-opacity duration-200 ease-out"
        enter-from-class="opacity-0"
        enter-to-class="opacity-100"
        leave-active-class="transition-opacity duration-150 ease-in"
        leave-from-class="opacity-100"
        leave-to-class="opacity-0"
      >
        <div
          v-if="isReasonModalOpen"
          class="fixed inset-0 bg-black/50 z-[100] flex items-center justify-center p-4"
          @click.self="closeReasonModal"
        >
          <div
            class="bg-white w-full max-w-[560px] rounded-[10px] border border-[#E8E8E8] p-5 lg:p-6"
          >
            <div class="flex items-center justify-between mb-5">
              <h3
                class="m-0 text-[16px] lg:text-[18px] font-bold text-[#091019]"
              >
                {{ strings.reasonModalTitle }}
              </h3>
              <button
                type="button"
                class="w-8 h-8 rounded-[6px] border border-[#E8E8E8] flex items-center justify-center text-[#091019] hover:bg-[#F6F6F6] transition-colors"
                aria-label="Close"
                @click="closeReasonModal"
              >
                <i class="ri-close-line text-[18px]" />
              </button>
            </div>

            <textarea
              v-model="reasonText"
              :placeholder="strings.reasonPlaceholder"
              rows="6"
              class="w-full resize-none border border-[#E8E8E8] rounded-[10px] px-4 py-3 text-[14px] text-[#091019] placeholder:text-[#A0A8B5] focus:outline-none focus:border-[#EF7E20] transition-colors min-h-[180px]"
            />

            <button
              type="button"
              class="mt-4 w-full h-12 bg-[#EF7E20] text-white text-[14px] font-bold hover:opacity-90 transition-opacity"
              @click="confirmReason"
            >
              {{ strings.confirm }}
            </button>
          </div>
        </div>
      </Transition>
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
</style>
