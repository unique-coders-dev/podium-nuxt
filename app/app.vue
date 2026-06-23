<script setup lang="ts">
const { locale, t } = useLocale()
const route = useRoute()

const isBareLayout = computed(() => route.path.endsWith('/sitemaps'))

const hideTopBar = ref(false)
let lastScrollY = 0
let ticking = false
const SCROLL_DELTA = 8
const TOPBAR_HEIGHT = 96

const update = () => {
  const currentY = Math.max(0, window.scrollY)

  if (currentY <= TOPBAR_HEIGHT) {
    hideTopBar.value = false
    lastScrollY = currentY
  } else if (Math.abs(currentY - lastScrollY) > SCROLL_DELTA) {
    hideTopBar.value = currentY > lastScrollY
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
  <div>
    <template v-if="isBareLayout">
      <NuxtPage />
    </template>
    <template v-else>
      <div class="sticky top-0 z-50 bg-white">
        <div
          class="overflow-hidden transition-[max-height] duration-300 ease-in-out"
          :class="hideTopBar ? 'max-h-0' : 'max-h-24'"
        >
          <LayoutTopBar />
        </div>
        <LayoutNavbar />
      </div>
      <div
        class="pt-[10px] pb-12 bg-no-repeat bg-top bg-cover"
        style="background-image: url('/images/bgImg.png')"
      >
        <NuxtPage />
      </div>
      <LayoutFooter />
    </template>
  </div>
</template>
