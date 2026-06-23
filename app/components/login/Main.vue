<script setup lang="ts">
const { t, locale, localePath } = useLocale();

const step = ref<'login' | 'verify' | 'success'>('login');
const verifying = ref(false);
const phone = ref('');
const otp = ref(['', '', '', '']);

const goVerify = () => {
  step.value = 'verify';
};

const verify = () => {
  if (verifying.value) return;
  verifying.value = true;
  setTimeout(() => {
    verifying.value = false;
    step.value = 'success';
  }, 2000);
};
</script>

<template>
  <main class="max-w-[1080px] mx-auto px-4 sm:px-6 lg:px-10 py-6 lg:py-10">
    <!-- Success state (full-width, centered) -->
    <div v-if="step === 'success'" class="min-h-[400px] flex items-center justify-center">
      <div class="flex flex-col items-center text-center">
        <img src="/images/party-popper.png" alt="" class="w-[100px] h-[100px] sm:w-[120px] sm:h-[120px] object-contain" />
        <p class="m-0 mt-6 text-[18px] sm:text-[20px] font-bold text-[#091019]">
          {{ t.checkout.signupSuccess }}
        </p>
        <p class="m-0 mt-3 text-[13px] sm:text-[14px] text-[#64768C] max-w-[560px] leading-relaxed">
          {{ t.checkout.signupSuccessSub }}
        </p>
        <NuxtLink
          :to="localePath('/')"
          class="mt-8 px-12 h-12 inline-flex items-center justify-center bg-[#EF7E20] text-white text-[15px] font-semibold hover:opacity-95 transition-opacity"
        >
          {{ t.checkout.shopNow }}
        </NuxtLink>
      </div>
    </div>

    <!-- Login / Verify state (two-column on desktop, stacked on mobile) -->
    <div v-else class="flex flex-col lg:flex-row items-stretch">
      <!-- Image side (right in RTL, left in LTR via natural flex direction) -->
      <div class="hidden lg:block lg:w-1/2 lg:h-[565px]">
        <img
          src="/images/loginImg.png"
          alt=""
          class="w-full h-full object-cover"
        />
      </div>

      <!-- Form side -->
      <div
        class="lg:w-1/2 lg:h-[565px] bg-white flex items-center justify-center px-4 sm:px-8 py-8 lg:py-0"
        style="box-shadow: 0px 4px 20px 0px #64646426"
      >
        <div class="w-full max-w-[420px]">
          <!-- Login step -->
          <template v-if="step === 'login'">
            <h2 class="m-0 text-[20px] sm:text-[22px] font-bold text-[#091019]" :class="locale === 'ar' ? 'text-right' : 'text-left'">
              {{ t.checkout.loginTitle }}
            </h2>
            <p class="m-0 mt-2 text-[12px] sm:text-[13px] text-[#64768C]" :class="locale === 'ar' ? 'text-right' : 'text-left'">
              {{ t.checkout.loginSubtitle }}
            </p>

            <!-- Phone input -->
            <div class="mt-6 flex gap-2" :dir="locale === 'ar' ? 'rtl' : 'ltr'">
              <input
                v-model="phone"
                type="text"
                :placeholder="t.checkout.phonePlaceholder"
                class="flex-1 min-w-0 h-11 px-4 rounded-[8px] bg-[#F6F6F6] text-[13px] text-[#091019] placeholder:text-gray-400 outline-none"
              />
              <button
                type="button"
                class="shrink-0 h-11 px-3 rounded-[8px] bg-[#F6F6F6] flex items-center gap-1.5 text-[13px] text-[#091019]"
              >
                <i class="ri-arrow-down-s-line text-base" />
                <span dir="ltr">+965</span>
                <span>🇸🇦</span>
              </button>
            </div>

            <button
              type="button"
              class="mt-5 w-full h-11 rounded-[8px] bg-[#EF7E20] text-white text-[13px] font-semibold hover:opacity-95 transition-opacity"
              @click="goVerify"
            >
              {{ t.checkout.sendCode }}
            </button>

            <NuxtLink
              :to="localePath('/')"
              class="mt-3 w-full h-11 rounded-[8px] border border-[#EF7E20] text-[#EF7E20] text-[13px] font-semibold hover:bg-[#EF7E20]/5 transition-colors flex items-center justify-center"
            >
              {{ t.checkout.continueGuest }}
            </NuxtLink>

            <div class="mt-6 flex items-center gap-3 text-[12px] text-[#64768C]">
              <span class="flex-1 border-t border-dashed border-gray-300" />
              {{ t.checkout.orSignWith }}
              <span class="flex-1 border-t border-dashed border-gray-300" />
            </div>

            <div dir="ltr" class="mt-5 flex items-center justify-center gap-3">
              <button
                type="button"
                class="w-10 h-10 rounded-full border border-gray-200 flex items-center justify-center hover:bg-gray-50 transition-colors"
                aria-label="Google"
              >
                <img src="/images/gLogo.png" alt="Google" class="h-4 w-auto" />
              </button>
              <button
                type="button"
                class="w-10 h-10 rounded-full border border-gray-200 flex items-center justify-center hover:bg-gray-50 transition-colors"
                aria-label="Apple"
              >
                <img src="/images/aLogo.png" alt="Apple" class="h-4 w-auto" />
              </button>
            </div>

            <p class="m-0 mt-6 text-center text-[12px] text-[#64768C]">
              {{ t.checkout.noAccount }}
              <NuxtLink
                :to="localePath('/register')"
                class="text-[#EF7E20] font-semibold underline"
              >
                {{ t.checkout.createAccount }}
              </NuxtLink>
            </p>
          </template>

          <!-- Verify step -->
          <template v-else-if="step === 'verify'">
            <h2 class="m-0 text-center text-[20px] sm:text-[22px] font-bold text-[#091019]">
              {{ t.checkout.otpTitle }}
            </h2>
            <p class="m-0 mt-2 text-center text-[12px] sm:text-[13px] text-[#64768C]">
              {{ t.checkout.otpSent }} <span dir="ltr">••••5678</span>
            </p>
            <p class="m-0 mt-1.5 text-center">
              <button
                type="button"
                class="text-[12px] text-[#EF7E20] underline"
                @click="step = 'login'"
              >
                {{ t.checkout.change }}
              </button>
            </p>

            <div dir="ltr" class="mt-6 flex items-center justify-center gap-3">
              <input
                v-for="(_, i) in otp"
                :key="i"
                v-model="otp[i]"
                type="text"
                maxlength="1"
                class="w-12 h-12 rounded-[8px] bg-[#F6F6F6] text-center text-[16px] font-bold text-[#091019] outline-none"
              />
            </div>

            <button
              type="button"
              class="mt-6 w-full h-11 rounded-[8px] bg-[#EF7E20] text-white text-[13px] font-semibold hover:opacity-95 transition-opacity flex items-center justify-center"
              @click="verify"
            >
              <i v-if="verifying" class="ri-loader-4-line text-lg animate-spin" />
              <template v-else>{{ t.checkout.verify }}</template>
            </button>

            <p class="m-0 mt-4 text-center text-[12px] text-[#64768C]">
              {{ t.checkout.noCode }}
              <a href="#" class="text-[#EF7E20] font-semibold underline">{{ t.checkout.resend }}</a>
            </p>
          </template>
        </div>
      </div>

    </div>
  </main>
</template>
