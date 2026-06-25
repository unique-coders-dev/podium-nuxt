<script setup lang="ts">
import emblaCarouselVue from "embla-carousel-vue";

const props = withDefaults(defineProps<{ compact?: boolean }>(), { compact: false });

const { t, locale, localePath } = useLocale();

const slides = computed(() => t.value.banner.slides);

const mobileBanners = [
  "/images/mobileBanner1.png",
  "/images/mobileBanner2.png",
  "/images/mobileBanner3.png",
  "/images/mobileBanner4.png",
];

const [emblaRef, emblaApi] = emblaCarouselVue({
  loop: true,
  direction: locale.value === "ar" ? "rtl" : "ltr",
});

const [mobileEmblaRef, mobileEmblaApi] = emblaCarouselVue({
  loop: true,
  direction: locale.value === "ar" ? "rtl" : "ltr",
});

const selectedIndex = ref(0);

const onSelect = () => {
  if (!emblaApi.value) return;
  selectedIndex.value = emblaApi.value.selectedScrollSnap();
};

const scrollTo = (index: number) => emblaApi.value?.scrollTo(index);

const goVisualLeft = () => {
  if (!emblaApi.value) return;
  locale.value === "ar"
    ? emblaApi.value.scrollNext()
    : emblaApi.value.scrollPrev();
};

const goVisualRight = () => {
  if (!emblaApi.value) return;
  locale.value === "ar"
    ? emblaApi.value.scrollPrev()
    : emblaApi.value.scrollNext();
};

watchEffect(() => {
  if (!emblaApi.value) return;
  emblaApi.value.on("select", onSelect);
  onSelect();
});

let mobileTimer: ReturnType<typeof setInterval> | null = null;

onMounted(() => {
  mobileTimer = setInterval(() => {
    mobileEmblaApi.value?.scrollNext();
  }, 4000);
});

onUnmounted(() => {
  if (mobileTimer) clearInterval(mobileTimer);
});
</script>

<template>
  <!-- Mobile banner: 137px, full-width, no arrows, no dots -->
  <section class="lg:hidden">
    <div ref="mobileEmblaRef" class="overflow-hidden">
      <div class="flex">
        <NuxtLink
          v-for="(image, i) in mobileBanners"
          :key="i"
          :to="localePath('/products')"
          class="shrink-0 grow-0 basis-full h-[137px]"
        >
          <img
            :src="image"
            alt=""
            class="w-full h-full object-cover"
          />
        </NuxtLink>
      </div>
    </div>
  </section>

  <!-- Desktop banner -->
  <section class="hidden lg:block">
    <div class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10">
      <div class="relative">
        <div ref="emblaRef" class="overflow-hidden rounded-[8px]">
          <div class="flex">
            <NuxtLink
              v-for="slide in slides"
              :key="slide.id"
              :to="localePath('/products')"
              class="relative shrink-0 grow-0 basis-full"
              :class="props.compact ? 'h-[200px] sm:h-[240px] lg:h-[280px]' : 'h-[220px] sm:h-[300px] lg:h-[390px]'"
            >
              <img
                :src="slide.image"
                :alt="slide.title"
                class="absolute inset-0 w-full h-full object-cover"
              />

              <!-- Desktop: side overlay -->
              <div
                class="hidden lg:flex absolute inset-y-0 flex-col items-center justify-center w-[420px] px-10 text-white"
                :class="locale === 'ar' ? 'left-10' : 'right-10'"
              >
                <h2 class="text-[40px] font-bold leading-tight text-center drop-shadow-md flex flex-col gap-4">
                  <span class="block">{{ slide.title }}</span>
                  <span class="block">{{ slide.subtitle }}</span>
                </h2>
                <button
                  type="button"
                  class="mt-12 w-[200px] h-[56px] rounded-[8px] text-white text-[16px] font-semibold hover:opacity-90 transition-opacity"
                  style="background: linear-gradient(90deg, #ef7e20 0%, #ffca9e 100%)"
                >
                  {{ t.banner.shopNow }}
                </button>
              </div>
            </NuxtLink>
          </div>
        </div>

        <button
          type="button"
          aria-label="Previous"
          class="absolute left-4 top-1/2 -translate-y-1/2 w-7 h-7 lg:w-12 lg:h-12 rounded-full bg-[#F8F8F8] flex items-center justify-center hover:opacity-90 transition-opacity shadow-[0_2px_8px_rgba(0,0,0,0.08)]"
          @click="goVisualLeft"
        >
          <i class="ri-arrow-left-s-line text-base lg:text-2xl text-[#1A1A1A]" />
        </button>
        <button
          type="button"
          aria-label="Next"
          class="absolute right-4 top-1/2 -translate-y-1/2 w-7 h-7 lg:w-12 lg:h-12 rounded-full bg-[#F8F8F8] flex items-center justify-center hover:opacity-90 transition-opacity shadow-[0_2px_8px_rgba(0,0,0,0.08)]"
          @click="goVisualRight"
        >
          <i class="ri-arrow-right-s-line text-base lg:text-2xl text-[#1A1A1A]" />
        </button>
      </div>

      <div class="mt-4 flex justify-center gap-2">
        <button
          v-for="(slide, i) in slides"
          :key="slide.id"
          type="button"
          :aria-label="`Go to slide ${i + 1}`"
          class="w-4 h-4 rounded-full transition-colors"
          :style="{
            backgroundColor: selectedIndex === i ? '#EF7E20' : '#D9D9D9',
          }"
          @click="scrollTo(i)"
        />
      </div>
    </div>
  </section>
</template>
