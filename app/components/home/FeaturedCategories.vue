<script setup lang="ts">
const { t, localePath } = useLocale();
</script>

<template>
  <section class="mt-10">
    <div class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10">
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-4">
        <NuxtLink
          v-for="item in t.featuredCategories.items"
          :key="item.id"
          :to="localePath('/products')"
          class="block rounded-[8px] overflow-hidden hover:opacity-95 transition-opacity"
        >
          <div
            class="h-[200px] sm:h-[250px] lg:h-[290px] flex items-center justify-center p-6"
            style="background: #f8f8f8"
          >
            <img
              :src="item.image"
              :alt="item.name"
              class="max-w-full max-h-full object-contain"
            />
          </div>
          <div
            class="h-[75px] flex flex-col items-center justify-center text-center px-3 gap-1"
            style="background: #cecece"
          >
            <p class="text-[14px] text-[#10161E]">{{ item.name }}</p>
            <p class="text-[18px] font-bold text-[#10161E]">
              {{ item.discount }}
            </p>
          </div>
        </NuxtLink>
      </div>
    </div>
  </section>
</template>
