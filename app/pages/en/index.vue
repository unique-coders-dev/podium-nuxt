<script setup lang="ts">
const { t } = useLocale();
</script>

<template>
  <main>
    <HomeBannerCarousel />
    <HomeCategoriesGrid />
    <HomeOffersBanner />
    <HomePromoBanner :banner="t.promoBanners[0]!" />
    <HomeProductsCarousel
      :section="t.products.section"
      :products="t.products.items"
      :free-delivery="t.products.freeDelivery"
    />
    <HomePromoBanner :banner="t.promoBanners[1]!" text-side="right" />
    <HomeProductsCarousel
      :section="t.productsWinterJackets.section"
      :products="t.productsWinterJackets.items"
      :free-delivery="t.products.freeDelivery"
      :rows="2"
    />
    <HomeBrandsGrid />
    <HomeVideoBanner />
    <HomeFeaturedCategories />
    <HomeProductsCarousel
      :section="t.productsDresses.section"
      :products="t.productsDresses.items"
      :free-delivery="t.products.freeDelivery"
    />
    <HomeProductsGrid />
  </main>
</template>
