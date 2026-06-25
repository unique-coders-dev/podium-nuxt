<script setup lang="ts">
const { t, localePath } = useLocale();
</script>

<template>
  <section class="mt-3 lg:mt-8">
    <div class="max-w-[1536px] mx-auto px-3 sm:px-6 lg:px-10">
      <div class="grid grid-cols-4 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 gap-x-2 sm:gap-x-6 gap-y-3 sm:gap-y-8">
        <NuxtLink
          v-for="item in t.categories.items"
          :key="item.id"
          :to="localePath('/products')"
          class="group block"
        >
          <div
            class="w-full overflow-hidden rounded-[4px] lg:rounded-[8px]"
            style="aspect-ratio: 1 / 1; max-width: 290px; margin: 0 auto"
          >
            <img
              :src="item.image"
              :alt="item.name"
              class="w-full h-full object-cover transition-transform duration-300 group-hover:scale-105"
            />
          </div>
          <div class="mt-1.5 lg:mt-3 text-center">
            <p class="text-[12px] lg:text-[14px] font-medium text-[#10161E] truncate">{{ item.name }}</p>
            <p class="mt-0.5 lg:mt-1 text-[11px] lg:text-[18px] font-medium lg:font-bold text-[#FF3F3F] lg:text-[#10161E] truncate">{{ item.discount }}</p>
          </div>
        </NuxtLink>
      </div>
    </div>
  </section>
</template>
