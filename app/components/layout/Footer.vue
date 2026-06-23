<script setup lang="ts">
const { t, localePath } = useLocale();

const socials = [
  { icon: "ri-facebook-fill", label: "Facebook", href: "#" },
  { icon: "ri-instagram-line", label: "Instagram", href: "#" },
  { icon: "ri-send-plane-fill", label: "Telegram", href: "#" },
];

const payments = [1, 2, 3, 4, 5];
</script>

<template>
  <footer class="bg-white border-t border-[#E8E8E8]">
    <div class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10 py-8 lg:py-10">

      <!-- Top section: logo + columns -->
      <div class="flex flex-col lg:flex-row gap-8 lg:gap-10 mb-8 lg:mb-10">
        <!-- Logo + description + socials -->
        <div class="w-full lg:w-[400px] lg:shrink-0 flex flex-col gap-4 lg:gap-6">
          <img
            src="/images/brandLogo.png"
            alt="Podium"
            class="w-[200px] lg:w-[300px] object-contain"
          />
          <p class="text-[14px] text-[#6F7B8B] leading-relaxed">
            {{ t.footer.description }}
          </p>
          <div class="flex items-center gap-3 mt-1">
            <a
              v-for="s in socials"
              :key="s.label"
              :href="s.href"
              :aria-label="s.label"
              class="w-[42px] h-[42px] rounded-full flex items-center justify-center text-white text-[18px] hover:opacity-90 transition-opacity"
              style="background: #ef7e20"
            >
              <i :class="s.icon" />
            </a>
          </div>
        </div>

        <!-- Link columns -->
        <div class="flex-1 grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-5 lg:gap-6">
          <div v-for="col in t.footer.columns" :key="col.title">
            <h3 class="text-[15px] lg:text-[16px] font-medium text-black mb-3 lg:mb-4">
              {{ col.title }}
            </h3>
            <ul class="flex flex-col gap-2 lg:gap-2.5">
              <li v-for="link in col.links" :key="link.label">
                <NuxtLink
                  :to="localePath(link.path)"
                  class="text-[13px] lg:text-[14px] text-[#6F7B8B] hover:text-black transition-colors"
                >
                  {{ link.label }}
                </NuxtLink>
              </li>
            </ul>
          </div>
        </div>
      </div>

      <!-- App download -->
      <div class="flex justify-start lg:justify-end mb-6 lg:mb-8">
        <div class="flex flex-col items-start">
          <p class="text-[14px] font-medium text-[#1F1F1F] mb-3">
            {{ t.footer.downloadApp }}
          </p>
          <div class="flex items-center gap-3" dir="ltr">
            <a href="#" aria-label="Google Play">
              <img
                src="/images/Google.png"
                alt="Google Play"
                class="h-9 lg:h-10 object-contain"
              />
            </a>
            <a href="#" aria-label="App Store">
              <img
                src="/images/Apple.png"
                alt="App Store"
                class="h-9 lg:h-10 object-contain"
              />
            </a>
          </div>
        </div>
      </div>

      <!-- Bottom: copyright + payments + badges -->
      <div class="flex flex-col sm:flex-row flex-wrap items-start sm:items-center justify-between gap-5">
        <!-- Copyright -->
        <div class="text-[12px] text-[#091019] flex flex-col gap-1">
          <p>{{ t.footer.copyright }}</p>
          <p>{{ t.footer.company }}</p>
          <p>{{ t.footer.registration }}</p>
        </div>

        <!-- Payment methods -->
        <div class="flex items-center gap-2 flex-wrap" dir="ltr">
          <div
            v-for="n in payments"
            :key="n"
            class="w-[60px] lg:w-[70px] h-[40px] lg:h-[45px] rounded-[4px] border border-[#E8E8E8] bg-white flex items-center justify-center"
          >
            <img
              :src="`/images/pay${n}.png`"
              alt="payment"
              class="max-w-[32px] lg:max-w-[36px] max-h-[18px] lg:max-h-[20px] object-contain"
            />
          </div>
        </div>

        <!-- Badges -->
        <div class="flex items-center gap-4 sm:gap-6" dir="ltr">
          <div class="flex items-center gap-2">
            <img src="/images/b2.png" alt="VAT" class="h-10 lg:h-12 object-contain" />
            <span class="text-[13px] lg:text-[14px] font-medium text-[#1F1F1F] tabular-nums">
              {{ t.footer.taxNumber }}
            </span>
          </div>
          <div class="flex items-center gap-2">
            <img
              src="/images/b1.jpg"
              alt="Saudi Business Center"
              class="h-9 lg:h-10 object-contain"
            />
            <span class="text-[13px] lg:text-[14px] font-medium text-[#1F1F1F]">
              Saudi Business Center
            </span>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>
