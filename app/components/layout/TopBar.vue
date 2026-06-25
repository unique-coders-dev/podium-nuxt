<script setup lang="ts">
const { t, switchLocalePath } = useLocale()

const announcements = computed(() => t.value.topbar.announcements)
const currentIndex = ref(0)
const visible = ref(true)

let autoTimer: ReturnType<typeof setInterval> | null = null

function fadeTo(index: number) {
  visible.value = false
  setTimeout(() => {
    currentIndex.value = index
    visible.value = true
  }, 300)
}

function prev() {
  const next = (currentIndex.value - 1 + announcements.value.length) % announcements.value.length
  fadeTo(next)
  resetTimer()
}

function next() {
  const next = (currentIndex.value + 1) % announcements.value.length
  fadeTo(next)
  resetTimer()
}

function resetTimer() {
  if (autoTimer) clearInterval(autoTimer)
  autoTimer = setInterval(() => {
    const n = (currentIndex.value + 1) % announcements.value.length
    fadeTo(n)
  }, 3000)
}

onMounted(() => resetTimer())
onUnmounted(() => { if (autoTimer) clearInterval(autoTimer) })
</script>

<template>
  <!-- Mobile topbar -->
  <div class="lg:hidden bg-[#EF7E20] text-white">
    <div class="h-[44px] px-3 flex items-center gap-3">
      <!-- Spacer to balance language button -->
      <div class="w-[55px] shrink-0" />

      <!-- Center announcement with arrows -->
      <div dir="ltr" class="flex-1 flex items-center justify-center gap-2 text-[13px] font-medium min-w-0">
        <button
          type="button"
          aria-label="Previous"
          class="shrink-0 flex items-center justify-center hover:opacity-80 transition-opacity"
          @click="prev"
        >
          <i class="ri-arrow-left-s-line text-[20px]" />
        </button>
        <span
          class="truncate announcement-text"
          :class="visible ? 'opacity-100' : 'opacity-0'"
        >
          {{ announcements[currentIndex] }}
        </span>
        <button
          type="button"
          aria-label="Next"
          class="shrink-0 flex items-center justify-center hover:opacity-80 transition-opacity"
          @click="next"
        >
          <i class="ri-arrow-right-s-line text-[20px]" />
        </button>
      </div>

      <!-- Language button -->
      <NuxtLink
        :to="switchLocalePath"
        dir="ltr"
        class="shrink-0 w-[55px] h-[28px] rounded-[4px] bg-white text-[#091019] flex items-center justify-center gap-1 text-[12px] font-medium"
      >
        <i class="ri-translate-2 text-[14px]" />
        <span>{{ t.topbar.language }}</span>
      </NuxtLink>
    </div>
  </div>

  <!-- Desktop topbar -->
  <div class="hidden lg:block bg-topbar text-white">
    <div class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10 h-[40px] py-2 flex items-center justify-between gap-3">
      <!-- Start side: language switch -->
      <NuxtLink
        :to="switchLocalePath"
        dir="ltr"
        class="shrink-0 flex items-center gap-1.5 text-[12px] sm:text-[13px] font-medium hover:opacity-80 transition-opacity"
      >
        <i class="ri-arrow-down-s-line text-base" />
        <span>{{ t.topbar.language }}</span>
        <i class="ri-global-line text-base" />
      </NuxtLink>

      <!-- Center: arrows + announcement -->
      <div dir="ltr" class="flex items-center gap-2 sm:gap-4 text-[11px] sm:text-[13px] font-medium min-w-0">
        <button
          class="hidden sm:flex w-6 h-6 items-center justify-center hover:opacity-80 transition-opacity shrink-0"
          aria-label="Previous"
          @click="prev"
        >
          <i class="ri-arrow-left-s-line text-xl" />
        </button>
        <span
          class="truncate announcement-text"
          :class="visible ? 'opacity-100' : 'opacity-0'"
        >
          {{ announcements[currentIndex] }}
        </span>
        <button
          class="hidden sm:flex w-6 h-6 items-center justify-center hover:opacity-80 transition-opacity shrink-0"
          aria-label="Next"
          @click="next"
        >
          <i class="ri-arrow-right-s-line text-xl" />
        </button>
      </div>

      <!-- Spacer (end side) -->
      <div class="hidden sm:block w-[80px] shrink-0" />
    </div>
  </div>
</template>

<style scoped>
.announcement-text {
  transition: opacity 0.3s ease;
}
</style>
