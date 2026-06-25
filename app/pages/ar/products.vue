<script setup lang="ts">
const { t, localePath } = useLocale();
const p = computed(() => t.value.productsPage);
</script>

<template>
  <div>
    <!-- Mobile design -->
    <ProductsMobilePage />

    <!-- Desktop design (hidden on mobile) -->
    <div
      class="hidden lg:block max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10 py-2"
    >
      <!-- Breadcrumbs -->
      <div class="mb-10 flex flex-col items-start">
        <nav class="flex items-center gap-1.5 flex-wrap">
          <template v-for="(crumb, i) in p.breadcrumbs" :key="crumb.label">
            <NuxtLink
              v-if="i < p.breadcrumbs.length - 1"
              :to="localePath(crumb.path)"
              class="text-[14px] text-[#686F77] hover:text-[#10161E] transition-colors"
              >{{ crumb.label }}</NuxtLink
            >
            <span v-else class="text-[14px] text-[#10161E] font-medium">{{
              crumb.label
            }}</span>
            <span
              v-if="i < p.breadcrumbs.length - 1"
              class="text-[14px] text-[#686F77]"
              >/</span
            >
          </template>
        </nav>
      </div>

      <div class="grid gap-6 items-start lg:grid-cols-[372px_1fr]">
        <!-- Filter sidebar (start side: right in RTL) -->
        <div
          class="sticky top-[calc(var(--header-h)_+_16px)] h-fit max-h-[calc(100vh_-_var(--header-h)_-_32px)] overflow-y-auto filter-scroll pe-1"
        >
          <ProductsFilterSidebar />
        </div>

        <!-- Main content -->
        <ProductsPageContent />
      </div>
    </div>
  </div>
</template>
