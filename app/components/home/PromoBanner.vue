<script setup lang="ts">
const { locale, localePath } = useLocale();

const props = withDefaults(
  defineProps<{
    banner: {
      image: string;
      title: string;
      subtitle: string;
      cta: string;
      path: string;
    };
    textSide?: "auto" | "left" | "right";
  }>(),
  { textSide: "auto" }
);

const sideClass = computed(() => {
  if (props.textSide === "right") return "right-10";
  if (props.textSide === "left") return "left-10";
  return locale.value === "ar" ? "left-10" : "right-10";
});
</script>

<template>
  <section class="mt-3 sm:mt-8">
    <div class="mx-auto sm:max-w-[1536px] sm:px-6 lg:px-10">
      <div class="relative h-[137px] sm:h-[300px] lg:h-[390px] overflow-hidden sm:rounded-[8px]">
        <img
          :src="banner.image"
          :alt="banner.title"
          class="absolute inset-0 w-full h-full object-cover object-top"
        />

        <!-- Mobile (sm-md): bottom overlay -->
        <div class="hidden sm:flex lg:hidden absolute inset-x-0 bottom-0 flex-col items-center justify-end pb-4 px-4 text-white bg-gradient-to-t from-black/60 to-transparent pt-10">
          <h2 class="text-[18px] sm:text-[24px] font-bold leading-tight text-center drop-shadow-md flex flex-col gap-1">
            <span class="block">{{ banner.title }}</span>
            <span class="block">{{ banner.subtitle }}</span>
          </h2>
          <NuxtLink
            :to="localePath('/products')"
            class="mt-3 w-[140px] sm:w-[160px] h-[38px] sm:h-[44px] rounded-[8px] text-white text-[13px] sm:text-[14px] font-semibold hover:opacity-90 transition-opacity flex items-center justify-center"
            style="background: linear-gradient(90deg, #ef7e20 0%, #ffca9e 100%)"
          >
            {{ banner.cta }}
          </NuxtLink>
        </div>

        <!-- Desktop: side overlay -->
        <div
          class="hidden lg:flex absolute inset-y-0 flex-col items-center justify-center w-[420px] px-10 text-white"
          :class="sideClass"
        >
          <h2 class="text-[40px] font-bold leading-tight text-center drop-shadow-md flex flex-col gap-4">
            <span class="block">{{ banner.title }}</span>
            <span class="block">{{ banner.subtitle }}</span>
          </h2>
          <NuxtLink
            :to="localePath('/products')"
            class="mt-12 w-[200px] h-[56px] rounded-[8px] text-white text-[16px] font-semibold hover:opacity-90 transition-opacity flex items-center justify-center"
            style="background: linear-gradient(90deg, #ef7e20 0%, #ffca9e 100%)"
          >
            {{ banner.cta }}
          </NuxtLink>
        </div>
      </div>
    </div>
  </section>
</template>
