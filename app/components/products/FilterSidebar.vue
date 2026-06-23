<script setup lang="ts">
const { t, locale, localePath } = useLocale();

const props = defineProps<{ hideHeader?: boolean }>();
const p = computed(() => t.value.productsPage);

// Section collapsed state (all open by default)
const collapsed = ref(new Set<string>());
const toggle = (k: string) => {
  if (collapsed.value.has(k)) collapsed.value.delete(k);
  else collapsed.value.add(k);
  collapsed.value = new Set(collapsed.value);
};
const isOpen = (k: string) => !collapsed.value.has(k);

// Expanded "show all" per section
const expanded = ref(new Set<string>());
const toggleExpand = (k: string) => {
  if (expanded.value.has(k)) expanded.value.delete(k);
  else expanded.value.add(k);
  expanded.value = new Set(expanded.value);
};
const isExpanded = (k: string) => expanded.value.has(k);

// Price range
const priceMin = ref(0);
const priceMax = ref(500);
const minPct = computed(() => (priceMin.value / 500) * 100);
const maxPct = computed(() => (priceMax.value / 500) * 100);
watch(priceMin, v => { if (v > priceMax.value) priceMin.value = priceMax.value; });
watch(priceMax, v => { if (v < priceMin.value) priceMax.value = priceMin.value; });

// Brand search
const brandSearch = ref('');

// Checked state
const checkedBrands = ref(new Set<string>());
const checkedCategories = ref(new Set<string>());
const checkedSizes = ref(new Set<string>());
const checkedColors = ref(new Set<string>());
const checkedDiscounts = ref(new Set<string>());
const checkedDelivery = ref(new Set<string>());
const checkedStyles = ref(new Set<string>());
const checkedMaterials = ref(new Set<string>());

const toggleCheck = (set: Ref<Set<string>>, val: string) => {
  if (set.value.has(val)) set.value.delete(val);
  else set.value.add(val);
  set.value = new Set(set.value);
};

// Locale-aware filter data
const fd = computed(() => {
  const ar = locale.value === 'ar';
  return {
    brands: ar
      ? [{ label: 'أديداس', count: 32 }, { label: 'آيري', count: 32 }, { label: 'آيدان ماتوكس', count: 32 }, { label: 'أداريا', count: 32 }, { label: 'أديداس', count: 32 }]
      : [{ label: 'Adidas', count: 32 }, { label: 'Airy', count: 32 }, { label: 'Adan Matox', count: 32 }, { label: 'Adaria', count: 32 }, { label: 'Adidas', count: 32 }],
    brandsTotal: 313,
    categories: ar
      ? [{ label: 'جميع الفساتين', count: 21425, main: true }, { label: 'فساتين ميدي', count: 32 }, { label: 'فساتين ماكسي', count: 32 }, { label: 'فساتين ميني', count: 32 }]
      : [{ label: 'All Dresses', count: 21425, main: true }, { label: 'Midi Dresses', count: 32 }, { label: 'Maxi Dresses', count: 32 }, { label: 'Mini Dresses', count: 32 }],
    sizes: [
      { label: 'XS', count: 6 }, { label: '37', count: 4 },
      { label: 'S', count: 6 }, { label: '38', count: 4 },
      { label: '39', count: 6 }, { label: '5', count: 2 },
      { label: '40', count: 6 }, { label: '6', count: 2 },
      { label: '40', count: 6 }, { label: '6', count: 2 },
    ],
    colors: ar
      ? [{ label: 'أسود', count: 345, hex: '#1A1A1A' }, { label: 'أحمر', count: 345, hex: '#E53935' }, { label: 'أزرق', count: 345, hex: '#1565C0' }, { label: 'وردي', count: 345, hex: '#F48FB1' }]
      : [{ label: 'Black', count: 345, hex: '#1A1A1A' }, { label: 'Red', count: 345, hex: '#E53935' }, { label: 'Blue', count: 345, hex: '#1565C0' }, { label: 'Pink', count: 345, hex: '#F48FB1' }],
    colorsTotal: 24,
    styles: ar
      ? [{ label: 'ارتداء يومي', count: 4653 }, { label: 'مساء', count: 3454 }, { label: 'محتشم', count: 9786 }, { label: 'للعمل', count: 4543 }, { label: 'حفلة', count: 4543 }, { label: 'رسمي', count: 4543 }]
      : [{ label: 'Casual', count: 4653 }, { label: 'Evening', count: 3454 }, { label: 'Modest', count: 9786 }, { label: 'Work', count: 4543 }, { label: 'Party', count: 4543 }, { label: 'Formal', count: 4543 }],
    stylesTotal: 214,
    materials: ar
      ? [{ label: 'بوليستر', count: 4653 }, { label: 'قطن', count: 3454 }, { label: 'مزيج بوليستر', count: 9786 }, { label: 'مزيج قطن', count: 4543 }, { label: 'حرير', count: 4543 }, { label: 'نايلون', count: 4543 }]
      : [{ label: 'Polyester', count: 4653 }, { label: 'Cotton', count: 3454 }, { label: 'Polyester Blend', count: 9786 }, { label: 'Cotton Blend', count: 4543 }, { label: 'Silk', count: 4543 }, { label: 'Nylon', count: 4543 }],
    materialsTotal: 25,
  };
});

const visibleBrands = computed(() => {
  const list = brandSearch.value
    ? fd.value.brands.filter(b => b.label.toLowerCase().includes(brandSearch.value.toLowerCase()))
    : fd.value.brands;
  return isExpanded('brands') ? list : list.slice(0, 5);
});
</script>

<template>
  <aside class="w-full">
    <!-- Header -->
    <div v-if="!props.hideHeader" class="mb-5 flex items-center h-[24px]">
      <h2 class="text-[18px] font-bold text-[#10161E]">{{ p.allFilters }}</h2>
    </div>

    <!-- Filter panel (white bg) -->
    <div class="bg-white rounded-[12px] p-4 pt-1">

    <!-- ── New Arrivals ── -->
    <div class="mb-4 mt-3">
      <button
        type="button"
        class="w-full flex items-center justify-between py-2.5 px-3 border border-[#F0F0F0] rounded-[6px] text-[14px] font-normal text-[#10161E] hover:bg-gray-50 transition-colors"
        @click="toggle('newArrivals')"
      >
        <span>{{ p.newArrivals }}</span>
        <img src="/images/newArrive.svg" alt="" width="20" height="20" class="shrink-0" />
      </button>
    </div>

    <!-- ── Brand ── -->
    <div class="border-b border-[#E5E5E5]">
      <button
        type="button"
        class="w-full flex items-center justify-between py-3 text-[14px] font-bold text-[#10161E]"
        @click="toggle('brands')"
      >
        <span>{{ p.brandFilter }}</span>
        <i
          class="ri-arrow-up-s-line text-[18px] text-[#686F77] transition-transform"
          :class="{ 'rotate-180': !isOpen('brands') }"
        />
      </button>

      <div v-show="isOpen('brands')" class="pb-3 flex flex-col gap-1">
        <!-- Search -->
        <div class="h-[50px] bg-[#F8F8F8] border border-[#E5E5E5] rounded-[6px] flex items-center px-3 gap-2 mb-2">
          <i class="ri-search-line text-[15px] text-[#9CA3AF]" />
          <input
            v-model="brandSearch"
            type="text"
            :placeholder="p.brandSearchPlaceholder"
            class="flex-1 min-w-0 bg-transparent text-[13px] text-[#1A1A1A] placeholder:text-[#9CA3AF] outline-none border-0"
          />
        </div>

        <label
          v-for="b in visibleBrands"
          :key="b.label"
          class="flex items-center gap-1.5 py-1.5 cursor-pointer"
        >
          <span class="text-[13px] text-[#10161E]">{{ b.label }}</span>
          <span class="text-[12px] text-[#9CA3AF]">({{ b.count }})</span>
          <input
            type="checkbox"
            :checked="checkedBrands.has(b.label)"
            class="ms-auto w-[15px] h-[15px] rounded-[3px] border-[#CECECE] accent-[#EF7E20] cursor-pointer shrink-0"
            @change="toggleCheck(checkedBrands, b.label)"
          />
        </label>

        <button
          type="button"
          class="flex items-center gap-1 text-[13px] text-[#686F77] mt-1 hover:text-[#1A1A1A] transition-colors"
          @click="toggleExpand('brands')"
        >
          <i :class="isExpanded('brands') ? 'ri-arrow-up-s-line' : 'ri-arrow-down-s-line'" class="text-[15px]" />
          <span>{{ p.showAllLabel }} ({{ fd.brandsTotal }})</span>
        </button>
      </div>
    </div>

    <!-- ── Categories ── -->
    <div class="border-b border-[#E5E5E5]">
      <button
        type="button"
        class="w-full flex items-center justify-between py-3 text-[14px] font-bold text-[#10161E]"
        @click="toggle('categories')"
      >
        <span>{{ p.categoriesFilter }}</span>
        <i
          class="ri-arrow-up-s-line text-[18px] text-[#686F77] transition-transform"
          :class="{ 'rotate-180': !isOpen('categories') }"
        />
      </button>

      <div v-show="isOpen('categories')" class="pb-3 flex flex-col gap-1">
        <div
          v-for="c in fd.categories"
          :key="c.label"
        >
          <!-- Main category (All Dresses) acts as a link-like row -->
          <div v-if="c.main" class="flex items-center justify-between py-1">
            <span class="flex items-center gap-1 text-[13px] font-medium text-[#10161E] cursor-pointer hover:text-[#EF7E20] transition-colors">
              <i class="ri-arrow-right-s-line text-[15px]" :class="{ 'rotate-180': locale === 'ar' }" />
              <span>{{ c.label }}</span>
            </span>
            <span class="text-[12px] text-[#9CA3AF]">({{ c.count.toLocaleString() }})</span>
          </div>
          <label v-else class="flex items-center gap-1.5 py-1.5 cursor-pointer">
            <span class="text-[13px] text-[#10161E]">{{ c.label }}</span>
            <span class="text-[12px] text-[#9CA3AF]">({{ c.count }})</span>
            <input
              type="checkbox"
              :checked="checkedCategories.has(c.label)"
              class="ms-auto w-[15px] h-[15px] rounded-[3px] border-[#CECECE] accent-[#EF7E20] cursor-pointer shrink-0"
              @change="toggleCheck(checkedCategories, c.label)"
            />
          </label>
        </div>
      </div>
    </div>

    <!-- ── Size ── -->
    <div class="border-b border-[#E5E5E5]">
      <button
        type="button"
        class="w-full flex items-center justify-between py-3 text-[14px] font-bold text-[#10161E]"
        @click="toggle('size')"
      >
        <span>{{ p.sizeFilter }}</span>
        <i
          class="ri-arrow-up-s-line text-[18px] text-[#686F77] transition-transform"
          :class="{ 'rotate-180': !isOpen('size') }"
        />
      </button>

      <div v-show="isOpen('size')" class="pb-3">
        <div class="grid grid-cols-2 gap-x-4 gap-y-1">
          <label
            v-for="s in fd.sizes"
            :key="s.label + s.count"
            class="flex items-center gap-1.5 py-1.5 cursor-pointer"
          >
            <span class="text-[13px] text-[#10161E]">{{ s.label }}</span>
            <span class="text-[12px] text-[#9CA3AF]">({{ s.count }})</span>
            <input
              type="checkbox"
              :checked="checkedSizes.has(s.label)"
              class="ms-auto w-[15px] h-[15px] rounded-[3px] border-[#CECECE] accent-[#EF7E20] cursor-pointer shrink-0"
              @change="toggleCheck(checkedSizes, s.label)"
            />
          </label>
        </div>
      </div>
    </div>

    <!-- ── Color ── -->
    <div class="border-b border-[#E5E5E5]">
      <button
        type="button"
        class="w-full flex items-center justify-between py-3 text-[14px] font-bold text-[#10161E]"
        @click="toggle('color')"
      >
        <span>{{ p.colorFilter }}</span>
        <i
          class="ri-arrow-up-s-line text-[18px] text-[#686F77] transition-transform"
          :class="{ 'rotate-180': !isOpen('color') }"
        />
      </button>

      <div v-show="isOpen('color')" class="pb-3 flex flex-col gap-1">
        <label
          v-for="c in fd.colors"
          :key="c.label"
          class="flex items-center gap-1.5 py-1.5 cursor-pointer"
        >
          <span
            class="w-[14px] h-[14px] rounded-[4px] shrink-0 border border-[#E5E5E5]"
            :style="{ backgroundColor: c.hex }"
          />
          <span class="text-[13px] text-[#10161E]">{{ c.label }}</span>
          <span class="text-[12px] text-[#9CA3AF]">({{ c.count }})</span>
          <input
            type="checkbox"
            :checked="checkedColors.has(c.label)"
            class="ms-auto w-[15px] h-[15px] rounded-[3px] border-[#CECECE] accent-[#EF7E20] cursor-pointer shrink-0"
            @change="toggleCheck(checkedColors, c.label)"
          />
        </label>

        <button
          type="button"
          class="flex items-center gap-1 text-[13px] text-[#686F77] mt-1 hover:text-[#1A1A1A] transition-colors"
          @click="toggleExpand('color')"
        >
          <i :class="isExpanded('color') ? 'ri-arrow-up-s-line' : 'ri-arrow-down-s-line'" class="text-[15px]" />
          <span>{{ p.showAllLabel }} ({{ fd.colorsTotal }})</span>
        </button>
      </div>
    </div>

    <!-- ── Price ── -->
    <div class="border-b border-[#E5E5E5]">
      <button
        type="button"
        class="w-full flex items-center justify-between py-3 text-[14px] font-bold text-[#10161E]"
        @click="toggle('price')"
      >
        <span>{{ p.priceFilter }}</span>
        <i
          class="ri-arrow-up-s-line text-[18px] text-[#686F77] transition-transform"
          :class="{ 'rotate-180': !isOpen('price') }"
        />
      </button>

      <div v-show="isOpen('price')" class="pb-4">
        <!-- Min / Max inputs -->
        <div class="flex items-center gap-2" dir="ltr">
          <div class="flex-1 h-9 border border-[#E5E5E5] rounded-[6px] flex items-center px-2 gap-1">
            <input
              v-model.number="priceMin"
              type="number"
              min="0"
              max="500"
              class="w-0 flex-1 text-[13px] text-[#10161E] bg-transparent outline-none"
            />
            <span class="text-[12px] text-[#686F77] shrink-0">{{ p.currency }}</span>
          </div>
          <div class="flex-1 h-9 border border-[#E5E5E5] rounded-[6px] flex items-center px-2 gap-1">
            <input
              v-model.number="priceMax"
              type="number"
              min="0"
              max="500"
              class="w-0 flex-1 text-[13px] text-[#10161E] bg-transparent outline-none"
            />
            <span class="text-[12px] text-[#686F77] shrink-0">{{ p.currency }}</span>
          </div>
        </div>

        <!-- Dual range slider -->
        <div class="price-slider-wrap" dir="ltr">
          <div class="price-slider-track" />
          <div
            class="price-slider-fill"
            :style="{ left: minPct + '%', right: (100 - maxPct) + '%' }"
          />
          <input type="range" v-model.number="priceMin" min="0" max="500" step="1" />
          <input type="range" v-model.number="priceMax" min="0" max="500" step="1" />
        </div>
      </div>
    </div>

    <!-- ── Discount ── -->
    <div class="border-b border-[#E5E5E5]">
      <button
        type="button"
        class="w-full flex items-center justify-between py-3 text-[14px] font-bold text-[#10161E]"
        @click="toggle('discount')"
      >
        <span>{{ p.discountFilter }}</span>
        <i
          class="ri-arrow-up-s-line text-[18px] text-[#686F77] transition-transform"
          :class="{ 'rotate-180': !isOpen('discount') }"
        />
      </button>

      <div v-show="isOpen('discount')" class="pb-3 flex flex-col gap-1">
        <label class="flex items-center gap-1.5 py-1.5 cursor-pointer">
          <span class="text-[13px] text-[#10161E]">{{ p.saleOnly }}</span>
          <span class="text-[12px] text-[#9CA3AF]">(3645)</span>
          <input type="checkbox" class="ms-auto w-[15px] h-[15px] rounded-[3px] border-[#CECECE] accent-[#EF7E20] cursor-pointer shrink-0" />
        </label>
        <label class="flex items-center gap-1.5 py-1.5 cursor-pointer">
          <span class="text-[13px] text-[#10161E]">{{ p.fullPriceOnly }}</span>
          <span class="text-[12px] text-[#9CA3AF]">(3645)</span>
          <input type="checkbox" class="ms-auto w-[15px] h-[15px] rounded-[3px] border-[#CECECE] accent-[#EF7E20] cursor-pointer shrink-0" />
        </label>
      </div>
    </div>

    <!-- ── Delivery Options ── -->
    <div class="border-b border-[#E5E5E5]">
      <button
        type="button"
        class="w-full flex items-center justify-between py-3 text-[14px] font-bold text-[#10161E]"
        @click="toggle('delivery')"
      >
        <span>{{ p.deliveryFilter }}</span>
        <i
          class="ri-arrow-up-s-line text-[18px] text-[#686F77] transition-transform"
          :class="{ 'rotate-180': !isOpen('delivery') }"
        />
      </button>

      <div v-show="isOpen('delivery')" class="pb-3 flex flex-col gap-1">
        <label v-for="item in [p.delivery90min, p.internationalDelivery, p.getItToday, p.getItTomorrow]" :key="item" class="flex items-center gap-1.5 py-1.5 cursor-pointer">
          <span class="text-[13px] text-[#10161E]">{{ item }}</span>
          <input type="checkbox" class="ms-auto w-[15px] h-[15px] rounded-[3px] border-[#CECECE] accent-[#EF7E20] cursor-pointer shrink-0" />
        </label>
      </div>
    </div>

    <!-- ── Style ── -->
    <div class="border-b border-[#E5E5E5]">
      <button
        type="button"
        class="w-full flex items-center justify-between py-3 text-[14px] font-bold text-[#10161E]"
        @click="toggle('style')"
      >
        <span>{{ p.styleFilter }}</span>
        <i
          class="ri-arrow-up-s-line text-[18px] text-[#686F77] transition-transform"
          :class="{ 'rotate-180': !isOpen('style') }"
        />
      </button>

      <div v-show="isOpen('style')" class="pb-3 flex flex-col gap-1">
        <label
          v-for="s in (isExpanded('style') ? fd.styles : fd.styles.slice(0, 5))"
          :key="s.label"
          class="flex items-center gap-1.5 py-1.5 cursor-pointer"
        >
          <span class="text-[13px] text-[#10161E]">{{ s.label }}</span>
          <span class="text-[12px] text-[#9CA3AF]">({{ s.count }})</span>
          <input
            type="checkbox"
            :checked="checkedStyles.has(s.label)"
            class="ms-auto w-[15px] h-[15px] rounded-[3px] border-[#CECECE] accent-[#EF7E20] cursor-pointer shrink-0"
            @change="toggleCheck(checkedStyles, s.label)"
          />
        </label>

        <button
          type="button"
          class="flex items-center gap-1 text-[13px] text-[#686F77] mt-1 hover:text-[#1A1A1A] transition-colors"
          @click="toggleExpand('style')"
        >
          <i :class="isExpanded('style') ? 'ri-arrow-up-s-line' : 'ri-arrow-down-s-line'" class="text-[15px]" />
          <span>{{ p.showAllLabel }} ({{ fd.stylesTotal }})</span>
        </button>
      </div>
    </div>

    <!-- ── Material ── -->
    <div class="border-b border-[#E5E5E5]">
      <button
        type="button"
        class="w-full flex items-center justify-between py-3 text-[14px] font-bold text-[#10161E]"
        @click="toggle('material')"
      >
        <span>{{ p.materialFilter }}</span>
        <i
          class="ri-arrow-up-s-line text-[18px] text-[#686F77] transition-transform"
          :class="{ 'rotate-180': !isOpen('material') }"
        />
      </button>

      <div v-show="isOpen('material')" class="pb-3 flex flex-col gap-1">
        <label
          v-for="m in (isExpanded('material') ? fd.materials : fd.materials.slice(0, 5))"
          :key="m.label"
          class="flex items-center gap-1.5 py-1.5 cursor-pointer"
        >
          <span class="text-[13px] text-[#10161E]">{{ m.label }}</span>
          <span class="text-[12px] text-[#9CA3AF]">({{ m.count }})</span>
          <input
            type="checkbox"
            :checked="checkedMaterials.has(m.label)"
            class="ms-auto w-[15px] h-[15px] rounded-[3px] border-[#CECECE] accent-[#EF7E20] cursor-pointer shrink-0"
            @change="toggleCheck(checkedMaterials, m.label)"
          />
        </label>

        <button
          type="button"
          class="flex items-center gap-1 text-[13px] text-[#686F77] mt-1 hover:text-[#1A1A1A] transition-colors"
          @click="toggleExpand('material')"
        >
          <i :class="isExpanded('material') ? 'ri-arrow-up-s-line' : 'ri-arrow-down-s-line'" class="text-[15px]" />
          <span>{{ p.showAllLabel }} ({{ fd.materialsTotal }})</span>
        </button>
      </div>
    </div>
    </div><!-- end white panel -->
  </aside>
</template>

<style scoped>
.price-slider-fill {
  background-color: #000000 !important;
}
input[type="range"]::-webkit-slider-thumb {
  background-color: #000000 !important;
}
input[type="range"]::-moz-range-thumb {
  background-color: #000000 !important;
}
</style>
