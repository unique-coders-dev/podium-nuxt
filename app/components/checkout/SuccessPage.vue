<script setup lang="ts">
const { t, localePath } = useLocale();
</script>

<template>
  <main class="h-[400px] flex items-center justify-center px-4">
    <div class="flex flex-col items-center text-center">
      <img src="/images/party-popper.png" alt="" class="w-[120px] h-[120px] object-contain" />
      <p class="m-0 mt-6 text-[18px] font-bold text-[#091019]">{{ t.checkout.orderSuccess }}</p>
      <NuxtLink :to="localePath('/')"
        class="mt-8 px-12 h-12 inline-flex items-center justify-center bg-[#EF7E20] text-white text-[15px] font-semibold">
        {{ t.checkout.continueShopping }}
      </NuxtLink>
    </div>
  </main>
</template>
