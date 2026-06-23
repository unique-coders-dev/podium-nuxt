<script setup lang="ts">
const props = defineProps<{ open: boolean; top: number }>();
const emit = defineEmits<{ close: [] }>();

const { t, locale } = useLocale();

const query = ref("");
const activeTab = ref(1);
const chips = ref<string[]>([]);

watch(
  () => props.open,
  (open) => {
    if (open) {
      query.value = "";
      activeTab.value = 1;
      chips.value = [...t.value.search.recentSearches];
    }
    if (import.meta.client) {
      document.body.style.overflow = open ? "hidden" : "";
    }
  },
);

const removeChip = (i: number) => chips.value.splice(i, 1);
const clearAll = () => (chips.value = []);

const recentlyViewedSection = computed(() => ({
  title: t.value.search.recentlyViewed,
  viewAll: "",
  path: "",
}));
</script>

<template>
  <Teleport to="body">
    <transition
      enter-active-class="transition-opacity duration-200"
      enter-from-class="opacity-0"
      enter-to-class="opacity-100"
      leave-active-class="transition-opacity duration-150"
      leave-from-class="opacity-100"
      leave-to-class="opacity-0"
    >
      <div
        v-if="open"
        class="fixed inset-x-0 bottom-0 z-[100] bg-black/40"
        :style="{ top: top + 'px' }"
        @click.self="emit('close')"
      >
        <div
          class="absolute left-[2%] right-[2%] lg:left-[10%] lg:right-[10%] top-0 bottom-0 bg-white overflow-y-auto"
          :dir="locale === 'ar' ? 'rtl' : 'ltr'"
          @click.stop
        >
          <!-- Header: search + cancel (cancel goes to end = left in RTL, right in LTR) -->
          <div class="flex items-center gap-4 px-4 sm:px-6 lg:px-10 pt-5 pb-4">
            <div
              class="flex-1 h-[44px] lg:h-[50px] bg-[#F8F8F8] rounded-[8px] flex items-center px-4 gap-2"
            >
              <i class="ri-search-line text-lg text-[#9CA3AF]" />
              <input
                v-model="query"
                type="text"
                :placeholder="t.navbar.searchPlaceholder"
                class="flex-1 min-w-0 bg-transparent border-0 outline-none focus:ring-0 text-[13px] text-[#1A1A1A] placeholder:text-[#9CA3AF]"
              />
            </div>
            <button
              type="button"
              class="shrink-0 flex items-center gap-1.5 text-[14px] text-[#1A1A1A] hover:opacity-80 transition-opacity"
              @click="emit('close')"
            >
              <span>{{ t.search.cancel }}</span>
              <i class="ri-close-line text-[20px]" />
            </button>
          </div>

          <!-- Tabs -->
          <div class="border-b border-[#E5E5E5] px-4 sm:px-6 lg:px-10">
            <nav class="flex items-stretch">
              <button
                v-for="(tab, i) in t.search.tabs"
                :key="tab"
                type="button"
                class="relative flex-1 py-3 text-[14px] sm:text-[15px] font-medium transition-colors"
                :class="activeTab === i ? 'text-[#1A1A1A]' : 'text-[#686F77] hover:text-[#1A1A1A]'"
                @click="activeTab = i"
              >
                {{ tab }}
                <span
                  v-if="activeTab === i"
                  class="absolute left-0 right-0 -bottom-px h-[3px] rounded bg-[#EF7E20]"
                />
              </button>
            </nav>
          </div>

          <!-- Recent searches -->
          <div v-if="chips.length" class="px-4 sm:px-6 lg:px-10 pt-5">
            <div class="flex items-center justify-between">
              <h3 class="m-0 text-[14px] font-semibold text-[#1A1A1A]">
                {{ t.search.recentTitle }}
              </h3>
              <button
                type="button"
                class="text-[12px] text-[#686F77] hover:text-[#1A1A1A] transition-colors"
                @click="clearAll"
              >
                {{ t.search.clearAll }}
              </button>
            </div>
            <div class="mt-3 flex flex-wrap gap-2">
              <span
                v-for="(chip, i) in chips"
                :key="i"
                class="inline-flex items-center gap-1.5 h-8 px-3 rounded-full border border-[#E5E5E5] text-[12px] text-[#1A1A1A]"
              >
                <button
                  type="button"
                  class="text-[#686F77] hover:text-[#1A1A1A] transition-colors"
                  @click="removeChip(i)"
                >
                  <i class="ri-close-line text-[14px]" />
                </button>
                <span>{{ chip }}</span>
              </span>
            </div>
          </div>

          <!-- Banner carousel (mounted fresh with v-if; embla initializes properly) -->
          <div class="pt-6">
            <HomeBannerCarousel compact />
          </div>

          <!-- Recently viewed products -->
          <HomeProductsCarousel
            :section="recentlyViewedSection"
            :products="t.products.items"
            :free-delivery="t.products.freeDelivery"
          />

          <div class="h-8" />
        </div>
      </div>
    </transition>
  </Teleport>
</template>
