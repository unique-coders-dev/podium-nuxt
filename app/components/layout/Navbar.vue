<script setup lang="ts">
const { t, locale, localePath } = useLocale();
const route = useRoute();

const searchQuery = ref("");
const profileOpen = ref(false);
const drawerOpen = ref(false);
const cartOpen = ref(false);
const categoryMenuOpen = ref(false);
const searchModalOpen = ref(false);

const drawerCategories = computed(() =>
  locale.value === "ar"
    ? [
        { key: "clothing", label: "ملابس" },
        { key: "shoes", label: "أحذية" },
        { key: "accessories", label: "إكسسوارات" },
        { key: "bags", label: "حقائب" },
        { key: "brands", label: "العلامات التجارية" },
        { key: "sports", label: "رياضة" },
        { key: "new", label: "وصل حديثاً" },
        { key: "featured", label: "مميز" },
        { key: "sale", label: "تخفيضات" },
      ]
    : [
        { key: "clothing", label: "Clothing" },
        { key: "shoes", label: "Shoes" },
        { key: "accessories", label: "Accessories" },
        { key: "bags", label: "Bags" },
        { key: "brands", label: "Brands" },
        { key: "sports", label: "Sports" },
        { key: "new", label: "New Arrivals" },
        { key: "featured", label: "Featured" },
        { key: "sale", label: "Sale" },
      ],
);

const drawerLabels = computed(() =>
  locale.value === "ar"
    ? { categories: "الأقسام", women: "النساء" }
    : { categories: "Categories", women: "Women" },
);

const drawerGenderOptions = computed(() =>
  locale.value === "ar"
    ? [
        { key: "women", label: "النساء" },
        { key: "men", label: "الرجال" },
        { key: "kids", label: "الأطفال" },
      ]
    : [
        { key: "women", label: "Women" },
        { key: "men", label: "Men" },
        { key: "kids", label: "Kids" },
      ],
);

const drawerGenderOpen = ref(false);
const drawerGender = ref<"women" | "men" | "kids">("women");
const drawerGenderLabel = computed(
  () =>
    drawerGenderOptions.value.find((g) => g.key === drawerGender.value)?.label
    ?? drawerGenderOptions.value[0].label,
);

const toggleDrawerGender = () => {
  drawerGenderOpen.value = !drawerGenderOpen.value;
};
const selectDrawerGender = (key: "women" | "men" | "kids") => {
  drawerGender.value = key;
  drawerGenderOpen.value = false;
};

const drawerEndIcon = computed(() =>
  locale.value === "ar" ? "ri-arrow-left-s-line" : "ri-arrow-right-s-line",
);

const mobileCategoryTabs = computed(() =>
  locale.value === "ar"
    ? [
        { key: "home", label: "المنزل", path: "/" },
        { key: "women", label: "نساء", path: "/products" },
        { key: "men", label: "رجال", path: "/products" },
        { key: "kids", label: "أطفال", path: "/products" },
        { key: "clothing", label: "ملابس", path: "/products" },
        { key: "shoes", label: "أحذية", path: "/products" },
      ]
    : [
        { key: "home", label: "Home", path: "/" },
        { key: "women", label: "Women", path: "/products" },
        { key: "men", label: "Men", path: "/products" },
        { key: "kids", label: "Kids", path: "/products" },
        { key: "clothing", label: "Clothing", path: "/products" },
        { key: "shoes", label: "Shoes", path: "/products" },
      ],
);
const activeMobileTab = ref<string>("home");

watch(
  () => route.path,
  (path) => {
    if (path.includes("/categories")) {
      activeMobileTab.value = "women";
    } else if (path === localePath("/") || path === "/") {
      activeMobileTab.value = "home";
    }
  },
  { immediate: true },
);
const profileWrapper = ref<HTMLElement | null>(null);
const headerRef = ref<HTMLElement | null>(null);
const headerBottom = ref(0);
const headerTop = ref(0);

const toggleProfile = () => {
  profileOpen.value = !profileOpen.value;
};
const closeProfile = () => {
  profileOpen.value = false;
};

const openDrawer = () => {
  drawerOpen.value = true;
  document.body.style.overflow = "hidden";
};

const closeDrawer = () => {
  drawerOpen.value = false;
  document.body.style.overflow = "";
};

const updateHeaderBottom = () => {
  if (headerRef.value) {
    const rect = headerRef.value.getBoundingClientRect();
    headerBottom.value = rect.bottom;
    headerTop.value = rect.top;
  }
};

const openCategoryMenu = () => {
  updateHeaderBottom();
  categoryMenuOpen.value = true;
};

const closeCategoryMenu = () => {
  categoryMenuOpen.value = false;
};

const openSearchModal = () => {
  updateHeaderBottom();
  searchModalOpen.value = true;
};

const closeSearchModal = () => {
  searchModalOpen.value = false;
};

const handleDocumentClick = (event: MouseEvent) => {
  if (!profileWrapper.value) return;
  if (!profileWrapper.value.contains(event.target as Node)) {
    profileOpen.value = false;
  }
};

const handleKeydown = (event: KeyboardEvent) => {
  if (event.key === "Escape") {
    profileOpen.value = false;
    if (drawerOpen.value) closeDrawer();
    categoryMenuOpen.value = false;
    searchModalOpen.value = false;
  }
};

onMounted(() => {
  document.addEventListener("click", handleDocumentClick);
  document.addEventListener("keydown", handleKeydown);
  window.addEventListener("scroll", updateHeaderBottom, { passive: true });
});

onBeforeUnmount(() => {
  document.removeEventListener("click", handleDocumentClick);
  document.removeEventListener("keydown", handleKeydown);
  window.removeEventListener("scroll", updateHeaderBottom);
  document.body.style.overflow = "";
});
</script>

<template>
  <header ref="headerRef" class="bg-white text-[#1A1A1A]">
    <!-- Mobile compact navbar -->
    <div class="lg:hidden">
      <div class="h-[40px] px-3 flex items-center justify-between gap-3">
        <button
          type="button"
          class="shrink-0 flex items-center justify-center hover:opacity-80 transition-opacity"
          aria-label="Open menu"
          @click="openDrawer"
        >
          <i class="ri-menu-line text-[24px]" />
        </button>
        <NuxtLink :to="localePath('/')" class="shrink-0 flex items-center">
          <img
            src="/images/brandLogo.png"
            :alt="t.siteName"
            class="object-contain h-[28px] w-auto"
          />
        </NuxtLink>
        <button
          type="button"
          class="shrink-0 flex items-center justify-center hover:opacity-80 transition-opacity"
          :aria-label="t.navbar.searchPlaceholder"
          @click="openSearchModal"
        >
          <i class="ri-search-line text-[20px]" />
        </button>
      </div>

      <!-- Mobile category tabs -->
      <nav class="border-b border-[#E5E5E5]">
        <div class="flex items-stretch justify-start gap-5 px-3 pb-2 overflow-x-auto">
          <NuxtLink
            v-for="cat in mobileCategoryTabs"
            :key="cat.key"
            :to="localePath(cat.path)"
            class="shrink-0 py-2 text-[14px] whitespace-nowrap transition-colors"
            :class="
              cat.key === activeMobileTab
                ? 'text-[#EF7E20] border-b-2 border-[#EF7E20] -mb-px font-medium'
                : 'text-[#686F77]'
            "
            @click="activeMobileTab = cat.key"
          >
            {{ cat.label }}
          </NuxtLink>
        </div>
      </nav>
    </div>

    <div class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10">
      <!-- Top row: logo + nav cards + search + icons -->
      <div class="hidden lg:flex items-center gap-3 lg:gap-6 h-[86px] py-4">
        <!-- Brand logo -->
        <NuxtLink :to="localePath('/')" class="shrink-0 flex items-center">
          <img
            src="/images/brandLogo.png"
            :alt="t.siteName"
            class="object-contain w-[110px] h-[40px] sm:w-[130px] sm:h-[47px] lg:w-[150px] lg:h-[54px]"
          />
        </NuxtLink>

        <!-- Nav cards (desktop only) -->
        <div class="hidden lg:flex items-center gap-5 shrink-0">
          <NuxtLink
            v-for="card in t.navbar.cards"
            :key="card.label"
            :to="localePath('/products')"
            class="flex items-center justify-between rounded-[8px] px-2 hover:opacity-90 transition-opacity"
            :style="{
              width: '130px',
              height: '54px',
              backgroundColor: card.highlight ? '#FFDCBE' : '#F8F8F8',
            }"
          >
            <span class="text-[13px] font-semibold text-[#1A1A1A] truncate">{{
              card.label
            }}</span>
            <img
              :src="card.img"
              :alt="card.label"
              class="object-cover rounded-[6px] shrink-0"
              style="width: 52px; height: 46px"
            />
          </NuxtLink>

          <!-- Extra text-only card -->
          <NuxtLink
            :to="localePath('/products')"
            class="flex items-center justify-center rounded-[8px] hover:opacity-90 transition-opacity bg-[#F8F8F8]"
            :style="{ width: '130px', height: '54px' }"
          >
            <span class="text-[14px] font-semibold text-[#1A1A1A]">{{
              t.navbar.links[0].label
            }}</span>
          </NuxtLink>
        </div>

        <!-- Spacer -->
        <div class="flex-1" />

        <!-- Search bar (tablet and up) -->
        <div class="hidden md:block w-[240px] lg:w-[360px] shrink-0">
          <div
            class="h-[44px] lg:h-[54px] bg-[#F8F8F8] border border-[#E5E5E5] rounded-[8px] flex items-center px-4 gap-2 cursor-pointer"
            @click="openSearchModal"
          >
            <i class="ri-search-line text-lg text-[#9CA3AF]" />
            <input
              v-model="searchQuery"
              type="text"
              :placeholder="t.navbar.searchPlaceholder"
              readonly
              class="flex-1 min-w-0 bg-transparent border-0 outline-none focus:ring-0 text-[13px] text-[#1A1A1A] placeholder:text-[#9CA3AF] cursor-pointer"
              @focus="openSearchModal"
            />
          </div>
        </div>

        <!-- End side: action icons -->
        <div
          class="flex items-center gap-2 sm:gap-3 lg:gap-4 shrink-0 text-[#10161E]"
        >
          <!-- Search icon (mobile only) -->
          <button
            type="button"
            class="md:hidden hover:opacity-80 transition-opacity"
            :aria-label="t.navbar.searchPlaceholder"
            @click="openSearchModal"
          >
            <i class="ri-search-line text-[20px]" />
          </button>

          <button
            class="hover:opacity-80 transition-opacity"
            :aria-label="t.navbar.cart"
            @click="cartOpen = true"
          >
            <i class="ri-shopping-cart-line text-[20px]" />
          </button>

          <button
            class="hidden sm:block hover:opacity-80 transition-opacity"
            :aria-label="t.navbar.wishlist"
          >
            <i class="ri-heart-line text-[20px]" />
          </button>

          <div class="hidden sm:block w-px h-6 bg-[#E5E5E5]"></div>

          <!-- Profile trigger + dropdown -->
          <div ref="profileWrapper" class="relative">
            <button
              dir="ltr"
              type="button"
              class="flex items-center gap-1 hover:opacity-80 transition-opacity"
              :aria-label="t.navbar.account"
              :aria-expanded="profileOpen"
              aria-haspopup="menu"
              @click="toggleProfile"
            >
              <i class="ri-user-line text-[20px]" />
              <i
                class="ri-arrow-down-s-line text-base transition-transform"
                :class="{ 'rotate-180': profileOpen }"
              />
            </button>

            <transition
              enter-active-class="transition ease-out duration-150"
              enter-from-class="opacity-0 -translate-y-1"
              enter-to-class="opacity-100 translate-y-0"
              leave-active-class="transition ease-in duration-100"
              leave-from-class="opacity-100 translate-y-0"
              leave-to-class="opacity-0 -translate-y-1"
            >
              <div
                v-if="profileOpen"
                role="menu"
                :dir="locale === 'ar' ? 'rtl' : 'ltr'"
                class="absolute top-full mt-6.5 w-[min(320px,calc(100vw-2rem))] bg-white rounded-[12px] shadow-[0px_4px_20px_0px_#64646426] border border-[#EEF0F2] py-2 z-50"
                :class="locale === 'ar' ? 'left-0' : 'right-0'"
              >
                <div class="flex items-center gap-3 px-4 py-3">
                  <div
                    class="w-6 h-6 rounded-full flex items-center justify-center text-white text-[11px] font-semibold shrink-0"
                    style="background-color: #ef7e20"
                  >
                    {{ t.profile.initials }}
                  </div>
                  <div class="flex flex-col leading-tight">
                    <span
                      class="text-[14px] font-semibold"
                      style="color: #10161e"
                      >{{ t.profile.greeting }}</span
                    >
                    <span class="text-[12px] text-[#9CA3AF] mt-0.5">{{
                      t.profile.username
                    }}</span>
                  </div>
                </div>

                <div class="h-px bg-[#EEF0F2] mx-4"></div>

                <ul class="py-1">
                  <li v-for="item in t.profile.menu" :key="item.label">
                    <NuxtLink
                      :to="localePath(item.path)"
                      role="menuitem"
                      class="flex items-center justify-between px-4 py-2.5 hover:bg-[#F8F8F8] transition-colors"
                      style="color: #686f77"
                      @click="closeProfile"
                    >
                      <span class="flex items-center gap-3">
                        <i :class="[item.icon, 'text-[18px]']" />
                        <span class="text-[14px]">{{ item.label }}</span>
                      </span>
                      <i
                        class="ri-arrow-right-s-line text-[18px]"
                        :class="{ 'rotate-180': locale === 'ar' }"
                      />
                    </NuxtLink>
                  </li>
                </ul>

                <div class="h-px bg-[#EEF0F2] mx-4 my-1"></div>

                <button
                  type="button"
                  class="w-full flex items-center gap-3 px-4 py-3 text-[#E53935] hover:bg-[#FFF5F5] transition-colors"
                  @click="closeProfile"
                >
                  <i class="ri-logout-box-r-line text-[18px]" />
                  <span class="text-[14px] font-medium">{{
                    t.profile.logout
                  }}</span>
                </button>
              </div>
            </transition>
          </div>

          <!-- Hamburger (below lg) -->
          <button
            type="button"
            class="lg:hidden hover:opacity-80 transition-opacity"
            aria-label="Open menu"
            @click="openDrawer"
          >
            <i class="ri-menu-line text-[24px]" />
          </button>
        </div>
      </div>
    </div>

    <!-- Bottom row: category links (desktop only) -->
    <div class="hidden lg:block border-t border-b border-[#CECECE]">
      <div
        class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10 h-[42px] py-2 flex items-center"
      >
        <button
          type="button"
          class="flex items-center gap-1.5 text-[14px] font-semibold text-[#1A1A1A] hover:opacity-80 transition-opacity shrink-0"
          @click="openCategoryMenu"
        >
          <span>{{ t.navbar.mainCategory.label }}</span>
          <i
            class="ri-arrow-down-s-line text-lg transition-transform duration-200"
            :class="{ 'rotate-180': categoryMenuOpen }"
          />
        </button>

        <div class="w-px h-4 bg-[#CECECE] mx-4 lg:mx-6 shrink-0"></div>

        <nav class="flex items-center gap-5 lg:gap-7 text-[#686F77]">
          <NuxtLink
            v-for="link in t.navbar.links"
            :key="link.label"
            :to="localePath('/products')"
            class="text-[13px] font-medium hover:text-[#1A1A1A] transition-colors whitespace-nowrap"
          >
            {{ link.label }}
          </NuxtLink>
        </nav>
      </div>
    </div>

    <!-- Cart Drawer -->
    <LayoutCartDrawer :open="cartOpen" @close="cartOpen = false" />

    <!-- Search Modal -->
    <SearchModal
      :open="searchModalOpen"
      :top="headerTop"
      @close="closeSearchModal"
    />

    <!-- Category Mega Menu -->
    <Teleport to="body">
      <!-- Backdrop -->
      <transition
        enter-active-class="transition ease-out duration-300"
        enter-from-class="opacity-0"
        enter-to-class="opacity-100"
        leave-active-class="transition ease-in duration-200"
        leave-from-class="opacity-100"
        leave-to-class="opacity-0"
      >
        <div
          v-if="categoryMenuOpen"
          class="fixed inset-0 bg-black/40 z-[54]"
          aria-hidden="true"
          @click="closeCategoryMenu"
        />
      </transition>

      <!-- Panel -->
      <transition
        enter-active-class="transition ease-out duration-250"
        enter-from-class="opacity-0 translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition ease-in duration-150"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 translate-y-2"
      >
        <div
          v-if="categoryMenuOpen"
          class="fixed z-[55] bg-white h-[610px]"
          :style="{
            top: headerBottom + 'px',
            left: 'calc(50% - 30vw)',
            width: '60vw',
          }"
          :dir="locale === 'ar' ? 'rtl' : 'ltr'"
        >
          <div class="flex gap-3 p-3 h-full">
            <NuxtLink
              v-for="cat in t.navbar.categoryMenu"
              :key="cat.label"
              :to="localePath(cat.path)"
              class="relative flex-1 bg-[#F8F8F8] overflow-hidden"
              @click="closeCategoryMenu"
            >
              <span
                class="absolute top-4 z-10 text-[18px] font-bold text-[#1A1A1A]"
                :class="locale === 'ar' ? 'right-4' : 'left-4'"
              >
                {{ cat.label }}
              </span>
              <img
                :src="cat.img"
                :alt="cat.label"
                class="absolute bottom-0 inset-x-0 w-full object-cover object-top"
                style="height: 560px"
              />
            </NuxtLink>
          </div>
        </div>
      </transition>
    </Teleport>

    <!-- Mobile drawer (teleported to body for correct z-index stacking) -->
    <Teleport to="body">
      <!-- Backdrop -->
      <transition
        enter-active-class="transition ease-out duration-300"
        enter-from-class="opacity-0"
        enter-to-class="opacity-100"
        leave-active-class="transition ease-in duration-200"
        leave-from-class="opacity-100"
        leave-to-class="opacity-0"
      >
        <div
          v-if="drawerOpen"
          class="fixed inset-0 bg-black/50 z-[60] lg:hidden"
          aria-hidden="true"
          @click="closeDrawer"
        />
      </transition>

      <!-- Drawer panel -->
      <transition
        enter-active-class="transition ease-out duration-300"
        :enter-from-class="
          locale === 'ar' ? 'translate-x-full' : '-translate-x-full'
        "
        enter-to-class="translate-x-0"
        leave-active-class="transition ease-in duration-200"
        leave-from-class="translate-x-0"
        :leave-to-class="
          locale === 'ar' ? 'translate-x-full' : '-translate-x-full'
        "
      >
        <div
          v-if="drawerOpen"
          :class="locale === 'ar' ? 'right-0' : 'left-0'"
          class="fixed top-0 h-full w-[300px] sm:w-[340px] dot-bg z-[70] lg:hidden flex flex-col shadow-2xl"
          role="dialog"
          aria-modal="true"
        >
          <!-- Drawer header: 109px white card with shadow -->
          <div
            class="bg-white shadow-[0px_4px_20px_0px_#64646426] shrink-0 h-[109px] flex flex-col justify-between px-5 py-4"
          >
            <!-- Top row: logo + close X (swapped) -->
            <div class="flex items-center justify-between">
              <NuxtLink :to="localePath('/')" @click="closeDrawer">
                <img
                  src="/images/brandLogo.png"
                  :alt="t.siteName"
                  class="object-contain h-[26px] w-auto"
                />
              </NuxtLink>
              <button
                type="button"
                class="w-8 h-8 flex items-center justify-center hover:opacity-80 transition-opacity"
                aria-label="Close menu"
                @click="closeDrawer"
              >
                <i class="ri-close-line text-[22px] text-[#1A1A1A]" />
              </button>
            </div>

            <!-- Bottom row: "Categories" label + women dropdown pill -->
            <div class="flex items-center justify-between">
              <span class="text-[14px] text-[#091019]">{{
                drawerLabels.categories
              }}</span>
              <div class="relative">
                <button
                  type="button"
                  class="flex items-center gap-1 px-3 py-1 border border-[#E5E5E5] rounded-[6px] text-[12px] text-[#091019] bg-white"
                  @click="toggleDrawerGender"
                >
                  <span>{{ drawerGenderLabel }}</span>
                  <i
                    class="ri-arrow-down-s-line text-[16px] transition-transform"
                    :class="{ 'rotate-180': drawerGenderOpen }"
                  />
                </button>
                <div
                  v-if="drawerGenderOpen"
                  class="absolute end-0 top-full mt-1 w-[120px] h-[110px] bg-white rounded-[8px] shadow-[0px_4px_20px_0px_#64646426] z-10 flex flex-col"
                >
                  <button
                    v-for="(g, idx) in drawerGenderOptions"
                    :key="g.key"
                    type="button"
                    class="flex-1 flex items-center justify-between px-3 text-[13px] text-[#091019]"
                    :class="{ 'border-b border-[#E5E5E5]': idx < drawerGenderOptions.length - 1 }"
                    @click="selectDrawerGender(g.key as 'women' | 'men' | 'kids')"
                  >
                    <span>{{ g.label }}</span>
                    <i
                      v-if="drawerGender === g.key"
                      class="ri-arrow-down-s-line text-[16px]"
                    />
                  </button>
                </div>
              </div>
            </div>
          </div>

          <!-- Category list (no bg, no dividers, tighter spacing) -->
          <div class="flex-1 overflow-y-auto">
            <NuxtLink
              v-for="cat in drawerCategories"
              :key="cat.key"
              :to="localePath('/products')"
              class="flex items-center justify-between px-5 py-2.5 hover:opacity-80 transition-opacity"
              @click="closeDrawer"
            >
              <span class="text-[14px] text-[#091019]">{{ cat.label }}</span>
              <i
                :class="drawerEndIcon"
                class="text-[20px] text-[#091019]"
              />
            </NuxtLink>
          </div>
        </div>
      </transition>
    </Teleport>
  </header>
</template>
