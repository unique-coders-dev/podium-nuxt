<script setup lang="ts">
const { t, locale, localePath } = useLocale();

const step = ref<'register' | 'verify' | 'success'>('register');
const verifying = ref(false);
const fullName = ref('');
const phone = ref('');
const gender = ref<'male' | 'female' | 'none'>('male');
const agreed = ref(false);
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
    <!-- Success state -->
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

    <!-- Register / Verify state (two-column on desktop, stacked on mobile) -->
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
          <!-- Register step -->
          <template v-if="step === 'register'">
            <h2 class="m-0 text-[20px] sm:text-[22px] font-bold text-[#091019]" :class="locale === 'ar' ? 'text-right' : 'text-left'">
              {{ t.checkout.signupTitle }}
            </h2>
            <p class="m-0 mt-2 text-[12px] sm:text-[13px] text-[#64768C]" :class="locale === 'ar' ? 'text-right' : 'text-left'">
              {{ t.checkout.signupSubtitle }}
            </p>

            <!-- Full name -->
            <input
              v-model="fullName"
              type="text"
              :placeholder="t.checkout.fullName"
              class="mt-5 w-full h-11 px-4 rounded-[8px] bg-[#F6F6F6] text-[13px] text-[#091019] placeholder:text-gray-400 outline-none"
            />

            <!-- Phone input -->
            <div class="mt-3 flex gap-2" :dir="locale === 'ar' ? 'rtl' : 'ltr'">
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

            <!-- Gender radios -->
            <div class="mt-4 flex items-center justify-start gap-5 text-[13px] text-[#091019]">
              <label class="flex items-center gap-2 cursor-pointer">
                <span>{{ t.checkout.genderMale }}</span>
                <input type="radio" name="reg-gender" value="male" :checked="gender === 'male'" class="w-4 h-4 accent-[#EF7E20] cursor-pointer" @change="gender = 'male'" />
              </label>
              <label class="flex items-center gap-2 cursor-pointer">
                <span>{{ t.checkout.genderFemale }}</span>
                <input type="radio" name="reg-gender" value="female" :checked="gender === 'female'" class="w-4 h-4 accent-[#EF7E20] cursor-pointer" @change="gender = 'female'" />
              </label>
              <label class="flex items-center gap-2 cursor-pointer">
                <span>{{ t.checkout.preferNotSay }}</span>
                <input type="radio" name="reg-gender" value="none" :checked="gender === 'none'" class="w-4 h-4 accent-[#EF7E20] cursor-pointer" @change="gender = 'none'" />
              </label>
            </div>

            <!-- Agree to terms -->
            <label class="mt-4 flex items-start gap-2 cursor-pointer text-[12px] text-[#64768C]">
              <span class="flex-1">{{ t.checkout.agreeToTerms }}</span>
              <input
                v-model="agreed"
                type="checkbox"
                class="w-4 h-4 mt-0.5 accent-[#EF7E20] cursor-pointer shrink-0"
              />
            </label>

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
              {{ t.checkout.alreadyHaveAccount }}
              <NuxtLink
                :to="localePath('/login')"
                class="text-[#EF7E20] font-semibold underline"
              >
                {{ t.checkout.logIn }}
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
                @click="step = 'register'"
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
