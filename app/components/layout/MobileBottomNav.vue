<script setup lang="ts">
defineProps<{ hidden?: boolean }>();

const { locale, localePath } = useLocale();
const route = useRoute();

const items = computed(() =>
  locale.value === "ar"
    ? [
        {
          key: "categories",
          label: "الفئات",
          icon: "ri-apps-2-line",
          activeIcon: "ri-apps-2-fill",
          path: "/categories",
        },
        {
          key: "cart",
          label: "السلة",
          icon: "ri-shopping-bag-line",
          activeIcon: "ri-shopping-bag-fill",
          path: "/cart",
        },
        {
          key: "wishlist",
          label: "المفضلة",
          icon: "ri-heart-line",
          activeIcon: "ri-heart-fill",
          path: "/account/wishlist",
        },
        {
          key: "profile",
          label: "الملف الشخصي",
          icon: "ri-user-line",
          activeIcon: "ri-user-fill",
          path: "/account",
        },
      ]
    : [
        {
          key: "categories",
          label: "Categories",
          icon: "ri-apps-2-line",
          activeIcon: "ri-apps-2-fill",
          path: "/categories",
        },
        {
          key: "cart",
          label: "Cart",
          icon: "ri-shopping-bag-line",
          activeIcon: "ri-shopping-bag-fill",
          path: "/cart",
        },
        {
          key: "wishlist",
          label: "Wishlist",
          icon: "ri-heart-line",
          activeIcon: "ri-heart-fill",
          path: "/account/wishlist",
        },
        {
          key: "profile",
          label: "Profile",
          icon: "ri-user-line",
          activeIcon: "ri-user-fill",
          path: "/account",
        },
      ]
);

function isActive(path: string) {
  const resolved = localePath(path);
  return route.path === resolved || route.path.startsWith(`${resolved}/`);
}
</script>

<template>
  <nav
    class="lg:hidden fixed bottom-0 inset-x-0 z-50 bg-white border-t border-[#E8E8E8] transition-transform duration-300 ease-out"
    :class="hidden ? 'translate-y-full' : 'translate-y-0'"
  >
    <div class="flex items-stretch h-[62px]">
      <template v-for="item in items" :key="item.key">
        <!-- Wishlist: button without link -->
        <button
          v-if="item.key === 'wishlist'"
          type="button"
          class="flex-1 flex flex-col items-center justify-center gap-1 text-[#686F77]"
        >
          <i :class="item.icon" class="text-[22px] leading-none" />
          <span class="text-[11px] font-medium leading-none">{{
            item.label
          }}</span>
          <span class="w-1 h-1 rounded-full bg-[#EF7E20] opacity-0" />
        </button>
        <!-- Other items: NuxtLink -->
        <NuxtLink
          v-else
          :to="localePath(item.path)"
          class="flex-1 flex flex-col items-center justify-center gap-1 transition-colors"
          :class="isActive(item.path) ? 'text-[#EF7E20]' : 'text-[#686F77]'"
        >
          <i
            :class="isActive(item.path) ? item.activeIcon : item.icon"
            class="text-[22px] leading-none"
          />
          <span class="text-[11px] font-medium leading-none">{{
            item.label
          }}</span>
          <span
            class="w-1 h-1 rounded-full bg-[#EF7E20]"
            :class="isActive(item.path) ? 'opacity-100' : 'opacity-0'"
          />
        </NuxtLink>
      </template>
    </div>
  </nav>
</template>
