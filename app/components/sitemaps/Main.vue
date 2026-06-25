<script setup lang="ts">
const { locale, localePath } = useLocale();

type Link = { name: string; path: string };

const isAr = computed(() => locale.value === 'ar');

const links = computed<Link[]>(() => isAr.value
  ? [
      { name: 'الرئيسية',           path: '/' },
      { name: 'المنتجات',           path: '/products' },
      { name: 'تفاصيل المنتج',      path: '/product/1' },
      { name: 'تسجيل الدخول',       path: '/login' },
      { name: 'إنشاء حساب',         path: '/register' },
      { name: 'السلة',              path: '/cart' },
      { name: 'الدفع',              path: '/checkout' },
      { name: 'تم الطلب بنجاح',     path: '/checkout/success' },
      { name: 'حسابي',              path: '/account' },
      { name: 'تفاصيل الحساب',      path: '/account/details' },
      { name: 'عناويني',            path: '/account/addresses' },
      { name: 'الإشعارات',          path: '/account/notifications' },
      { name: 'طلباتي',             path: '/account/orders' },
      { name: 'تفاصيل الطلب',       path: '/account/orders/1' },
      { name: 'النقاط',             path: '/account/points' },
      { name: 'تتبع الطلبات',       path: '/account/track-orders' },
      { name: 'المحفظة',            path: '/account/wallet' },
      { name: 'إرجاع المنتجات',     path: '/returns' },
      { name: 'تتبع الإرجاع',       path: '/returns/success' },
      { name: 'مراجعة طلب الإرجاع', path: '/returns/review' },
      { name: 'إلغاء طلب الإرجاع',  path: '/returns/cancel' },
      { name: 'خريطة الموقع',       path: '/sitemaps' },
    ]
  : [
      { name: 'Home',               path: '/' },
      { name: 'Products',           path: '/products' },
      { name: 'Product Detail',     path: '/product/1' },
      { name: 'Login',              path: '/login' },
      { name: 'Register',           path: '/register' },
      { name: 'Cart',               path: '/cart' },
      { name: 'Checkout',           path: '/checkout' },
      { name: 'Order Success',      path: '/checkout/success' },
      { name: 'My Account',         path: '/account' },
      { name: 'Account Details',    path: '/account/details' },
      { name: 'My Addresses',       path: '/account/addresses' },
      { name: 'Notifications',      path: '/account/notifications' },
      { name: 'My Orders',          path: '/account/orders' },
      { name: 'Order Detail',       path: '/account/orders/1' },
      { name: 'Points History',     path: '/account/points' },
      { name: 'Track Orders',       path: '/account/track-orders' },
      { name: 'Wallet History',     path: '/account/wallet' },
      { name: 'Returns / Refund',   path: '/returns' },
      { name: 'Return Tracking',    path: '/returns/success' },
      { name: 'Review Return',      path: '/returns/review' },
      { name: 'Cancel Return',      path: '/returns/cancel' },
      { name: 'Sitemaps',           path: '/sitemaps' },
    ]);
</script>

<template>
  <main
    class="min-h-screen px-6 py-10 bg-white text-[#1A1A1A]"
    :dir="isAr ? 'rtl' : 'ltr'"
  >
    <div class="max-w-[720px] mx-auto">
      <h1 class="m-0 text-[24px] font-bold mb-6">
        {{ isAr ? 'خريطة الموقع' : 'Sitemaps' }}
      </h1>
      <ul class="flex flex-col gap-3">
        <li v-for="link in links" :key="link.path">
          <NuxtLink
            :to="localePath(link.path)"
            class="text-[15px] text-[#1A1A1A] hover:text-[#EF7E20] hover:underline transition-colors"
          >
            {{ link.name }}
          </NuxtLink>
        </li>
      </ul>
    </div>
  </main>
</template>
