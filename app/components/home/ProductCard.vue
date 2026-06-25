<script setup lang="ts">
const { locale, localePath } = useLocale();

defineProps<{
  product: {
    id: number;
    image: string;
    brand: string;
    name: string;
    price: number;
    originalPrice: number;
    discount: number;
    currency: string;
    rating: number;
    reviews: number;
    colors: number;
    cashback: string;
  };
  freeDelivery: string;
}>();
</script>

<template>
  <NuxtLink :to="localePath(`/product/${product.id}`)" class="block group w-[145px] sm:w-full">
  <article
    :dir="locale === 'ar' ? 'rtl' : 'ltr'"
    class="relative bg-white rounded-[8px] h-[314px] sm:h-[382px] flex flex-col shadow-[0px_4px_20px_0px_#64646426] transition-[transform,box-shadow] duration-300 ease-out group-hover:-translate-y-1 group-hover:shadow-[0px_12px_32px_0px_#6464644D]"
  >
    <div class="relative h-[192px] sm:h-[260px] overflow-hidden rounded-t-[8px]">
      <img
        :src="product.image"
        :alt="product.name"
        class="w-full h-full object-cover transition-transform duration-500 ease-out group-hover:scale-105"
      />

      <div
        dir="ltr"
        class="absolute top-0 flex items-center gap-1 bg-white px-2 py-1 text-[11px] font-medium shadow-[0px_4px_20px_0px_#64646426]"
        :class="
          locale === 'ar'
            ? 'left-0 rounded-br-[8px]'
            : 'right-0 rounded-bl-[8px]'
        "
      >
        <span class="text-[10px] text-[#686F77]">({{ product.reviews }})</span>
        <span>{{ product.rating }}</span>
        <i class="ri-star-fill text-[12px]" style="color: #bf9935" />
      </div>

      <div
        dir="ltr"
        class="absolute bottom-0 bg-white px-2 py-1 flex items-center gap-1"
        :class="locale === 'ar' ? 'left-0' : 'right-0'"
      >
        <span
          class="text-[10px] font-medium text-[#10161E] leading-none"
          dir="ltr"
        >
          +{{ product.colors }}
        </span>
        <span
          class="block w-4 h-4 rounded-full shrink-0"
          style="
            background: linear-gradient(
              360deg,
              #ff7669 12.98%,
              #00db21 50%,
              #ffc169 85.1%
            );
          "
        />
      </div>

      <div
        class="absolute bottom-0 px-2 py-1 text-white text-[8px] whitespace-nowrap max-w-[80%] overflow-hidden"
        :class="locale === 'ar' ? 'right-0' : 'left-0'"
        style="background: #d4342a"
      >
        {{ product.cashback }}
      </div>
    </div>

    <div class="flex-1 p-3 flex flex-col gap-1">
      <div class="flex items-center justify-between">
        <span class="text-[13px] font-medium text-[#10161E]">
          {{ product.brand }}
        </span>
        <button type="button" aria-label="Favorite">
          <i class="ri-heart-line text-[18px] text-[#10161E]" />
        </button>
      </div>

      <p class="text-[13px] text-[#686F77] truncate">
        {{ product.name }}
      </p>

      <div class="flex items-center gap-2 mt-1">
        <span class="text-[16px] font-[500] text-[#10161E]">
          {{ product.price }} {{ product.currency }}
        </span>
        <span class="text-[12px] line-through text-[#686F77]">
          {{ product.originalPrice.toFixed(2) }}
        </span>
        <span
          class="text-[12px] text-white px-2.5 py-1 rounded-[24px] leading-none flex items-center"
          style="background: #ef7e20"
        >
          <span dir="ltr">-{{ product.discount }}%</span>
        </span>
      </div>

      <p class="text-[12px] text-[#686F77]">
        {{ freeDelivery }}
      </p>
    </div>
  </article>
  </NuxtLink>
</template>
