<script setup lang="ts">
const { t, localePath } = useLocale();
const p = computed(() => t.value.productsPage);

const filterOpen = ref(false);
const openFilter = () => {
  filterOpen.value = true;
  document.body.style.overflow = "hidden";
};
const closeFilter = () => {
  filterOpen.value = false;
  document.body.style.overflow = "";
};
</script>

<template>
  <div class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10 py-2">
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

    <!-- Mobile filter button -->
    <div class="lg:hidden mb-4">
      <button
        type="button"
        class="flex items-center gap-2 px-4 py-2 bg-white border border-[#E5E5E5] rounded-[8px] text-[14px] font-medium text-[#10161E] hover:bg-[#F8F8F8] transition-colors"
        @click="openFilter"
      >
        <i class="ri-equalizer-line text-[16px]" />
        <span>{{ p.allFilters }}</span>
      </button>
    </div>

    <div class="grid gap-6 items-start lg:grid-cols-[372px_1fr]">
      <!-- Filter sidebar (start side: right in RTL) -->
      <div class="hidden lg:block sticky top-[calc(var(--header-h)_+_16px)] h-fit max-h-[calc(100vh_-_var(--header-h)_-_32px)] overflow-y-auto filter-scroll pe-1">
        <ProductsFilterSidebar />
      </div>

      <!-- Main content -->
      <ProductsPageContent />
    </div>

    <!-- Mobile filter drawer -->
    <Teleport to="body">
      <transition
        enter-active-class="transition-opacity ease-out duration-200"
        enter-from-class="opacity-0"
        enter-to-class="opacity-100"
        leave-active-class="transition-opacity ease-in duration-150"
        leave-from-class="opacity-100"
        leave-to-class="opacity-0"
      >
        <div
          v-if="filterOpen"
          class="fixed inset-0 bg-black/40 z-40 lg:hidden"
          @click="closeFilter"
        />
      </transition>

      <transition
        enter-active-class="transition-transform ease-out duration-300"
        enter-from-class="translate-x-full"
        enter-to-class="translate-x-0"
        leave-active-class="transition-transform ease-in duration-200"
        leave-from-class="translate-x-0"
        leave-to-class="translate-x-full"
      >
        <div
          v-if="filterOpen"
          class="fixed top-0 right-0 bottom-0 w-[372px] max-w-[calc(100vw-3rem)] bg-[#F8F8F8] z-50 overflow-y-auto lg:hidden flex flex-col"
        >
          <!-- Drawer header -->
          <div
            class="sticky top-0 bg-[#F8F8F8] px-4 py-3 flex items-center justify-between border-b border-[#E5E5E5] shrink-0"
          >
            <h2 class="text-[18px] font-bold text-[#10161E]">
              {{ p.allFilters }}
            </h2>
            <button
              type="button"
              class="w-8 h-8 flex items-center justify-center rounded-full hover:bg-[#E5E5E5] transition-colors"
              @click="closeFilter"
            >
              <i class="ri-close-line text-[20px] text-[#10161E]" />
            </button>
          </div>
          <!-- Filter content -->
          <div class="p-4 flex-1">
            <ProductsFilterSidebar :hide-header="true" />
          </div>
        </div>
      </transition>
    </Teleport>
  </div>
</template>
