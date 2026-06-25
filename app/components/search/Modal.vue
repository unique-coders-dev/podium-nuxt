<script setup lang="ts">
const props = defineProps<{ open: boolean; top: number }>();
const emit = defineEmits<{ close: [] }>();

const { t, locale } = useLocale();

const query = ref("");
const chips = ref<string[]>([]);

watch(
  () => props.open,
  (open) => {
    if (open) {
      query.value = "";
      chips.value = [...t.value.search.recentSearches].slice(0, 6);
    }
  },
);

const recentTitle = computed(
  () =>
    t.value.search.recentSearches?.length && t.value.search.recentTitle
      ? t.value.search.recentTitle
      : locale.value === "ar"
        ? "عمليات البحث الأخيرة"
        : "Recent Searches",
);
const categoriesTitle = computed(() =>
  locale.value === "ar" ? "الفئات الشائعة" : "Popular Categories",
);

const searchCategories = computed(() =>
  (t.value.categories?.items ?? []).slice(0, 12).map((c: { image: string; name: string }) => ({
    img: c.image,
    label: c.name,
  })),
);
</script>

<template>
  <Teleport to="body">
    <transition
      enter-active-class="transition-all duration-200 ease-out"
      enter-from-class="opacity-0 -translate-y-2"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition-all duration-150 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-2"
    >
      <div
        v-if="open"
        class="fixed inset-x-3 lg:inset-x-[10%] z-[200] bg-[#F6F6F6] rounded-[12px] shadow-[0px_8px_24px_0px_#64646426] overflow-y-auto px-4 py-4"
        :style="{ top: top + 'px', height: '286px' }"
        :dir="locale === 'ar' ? 'rtl' : 'ltr'"
      >
        <!-- Backdrop to close -->
        <div
          class="fixed inset-0 z-[-1]"
          @click="emit('close')"
        />

        <!-- Header: heading + close X -->
        <div class="flex items-center justify-between mb-3">
          <p
            class="m-0 text-[13px] font-normal"
            style="color: #10161E"
          >
            {{ recentTitle }}
          </p>
          <button
            type="button"
            class="w-7 h-7 flex items-center justify-center hover:opacity-80 transition-opacity"
            aria-label="Close"
            @click="emit('close')"
          >
            <i class="ri-close-line text-[22px] text-[#091019]"></i>
          </button>
        </div>

        <!-- Recent searches chips -->
        <div class="flex flex-wrap gap-2 mb-5">
          <button
            v-for="term in chips"
            :key="term"
            type="button"
            class="flex items-center gap-1.5 h-8 px-3 rounded-[16px] border text-[12px] font-medium text-[#091019]"
            style="border-color: #e8e8e8"
            @click="query = term"
          >
            <i class="ri-arrow-go-back-line text-[12px] text-[#EF7E20]" />
            {{ term }}
          </button>
        </div>

        <!-- Divider -->
        <div class="h-px bg-[#E8E8E8] -mx-4 mb-3"></div>

        <!-- Popular categories -->
        <p
          class="m-0 text-[13px] font-normal mb-3"
          style="color: #10161E"
        >
          {{ categoriesTitle }}
        </p>
        <div
          class="flex gap-4 overflow-x-auto"
          style="scrollbar-width: none"
        >
          <div
            v-for="cat in searchCategories"
            :key="cat.label"
            class="flex flex-col items-center gap-1.5 shrink-0"
          >
            <img
              :src="cat.img"
              :alt="cat.label"
              class="object-cover"
              style="width: 55px; height: 55px; border-radius: 8px"
            />
            <span class="text-[11px] font-medium text-[#091019]">{{
              cat.label
            }}</span>
          </div>
        </div>
      </div>
    </transition>
  </Teleport>
</template>
