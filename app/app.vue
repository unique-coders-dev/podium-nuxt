<script setup lang="ts">
const { locale, t } = useLocale()
const route = useRoute()

const isBareLayout = computed(() => route.path.endsWith('/sitemaps'))
const isProductPage = computed(() => /\/product\/[^/]+/.test(route.path))
const isCheckoutPage = computed(() => route.path.includes('/checkout') && !route.path.includes('/checkout/success'))
const isAccountPage = computed(() => route.path.includes('/account'))

const hideTopBar = useState<boolean>('hideTopBar', () => false)
const hideBottomBar = useState<boolean>('hideBottomBar', () => false)
let lastScrollY = 0
let ticking = false
const SCROLL_DELTA = 8
const TOPBAR_HEIGHT = 96

const update = () => {
  const currentY = Math.max(0, window.scrollY)

  if (currentY <= TOPBAR_HEIGHT) {
    hideTopBar.value = false
    hideBottomBar.value = false
    lastScrollY = currentY
  } else if (Math.abs(currentY - lastScrollY) > SCROLL_DELTA) {
    const goingDown = currentY > lastScrollY
    hideTopBar.value = goingDown
    hideBottomBar.value = goingDown
    lastScrollY = currentY
  }
  ticking = false
}

const handleScroll = () => {
  if (!ticking) {
    ticking = true
    requestAnimationFrame(update)
  }
}

onMounted(() => {
  lastScrollY = Math.max(0, window.scrollY)
  window.addEventListener('scroll', handleScroll, { passive: true })
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', handleScroll)
})

useHead({
  htmlAttrs: {
    dir: computed(() => t.value.dir),
    lang: computed(() => locale.value),
  },
})
</script>

<template>
  <div :style="{ '--header-h': hideTopBar ? '128px' : '168px' }">
    <template v-if="isBareLayout">
      <NuxtPage />
    </template>
    <template v-else>
      <div class="sticky top-0 z-50 bg-white" :class="(isCheckoutPage || isProductPage) ? 'hidden lg:block' : ''">
        <div
          class="overflow-hidden transition-[max-height] duration-300 ease-in-out"
          :class="hideTopBar ? 'max-h-0' : 'max-h-24'"
        >
          <LayoutTopBar />
        </div>
        <div :class="isAccountPage ? 'hidden lg:block' : ''">
          <LayoutNavbar />
        </div>
      </div>
      <div class="dot-bg lg:pt-[10px] pb-[80px] lg:pb-12">
        <NuxtPage />
      </div>
      <div class="hidden lg:block">
        <LayoutFooter />
      </div>
      <LayoutMobileBottomNav :hidden="hideBottomBar" />
    </template>
  </div>
</template>
