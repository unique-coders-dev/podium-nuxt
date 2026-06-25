<script setup lang="ts">
const videoRef = ref<HTMLVideoElement | null>(null);
const isHovered = ref(false);
const isPlaying = ref(false);
const isEnded = ref(false);
const isMuted = ref(true);
const currentTime = ref(0);
const duration = ref(0);
const playbackRate = ref(1);

const speeds = [1, 1.25, 1.5, 2, 0.5, 0.75];

const formatTime = (s: number) => {
  if (!Number.isFinite(s)) return "0:00";
  const m = Math.floor(s / 60);
  const sec = Math.floor(s % 60)
    .toString()
    .padStart(2, "0");
  return `${m}:${sec}`;
};

const progressPercent = computed(() =>
  duration.value ? (currentTime.value / duration.value) * 100 : 0,
);

const syncDuration = () => {
  if (!videoRef.value) return;
  const d = videoRef.value.duration;
  if (Number.isFinite(d) && d > 0) duration.value = d;
};

const onTimeUpdate = () => {
  if (!videoRef.value) return;
  currentTime.value = videoRef.value.currentTime;
  if (!duration.value) syncDuration();
};

const onLoadedMetadata = syncDuration;
const onDurationChange = syncDuration;

const onPlay = () => {
  isPlaying.value = true;
  isEnded.value = false;
};

const onPause = () => {
  isPlaying.value = false;
};

const onEnded = () => {
  isEnded.value = true;
  isPlaying.value = false;
};

const togglePlay = () => {
  if (!videoRef.value) return;
  if (videoRef.value.paused || videoRef.value.ended) videoRef.value.play();
  else videoRef.value.pause();
};

const replay = () => {
  if (!videoRef.value) return;
  videoRef.value.currentTime = 0;
  videoRef.value.play();
};

const toggleMute = () => {
  if (!videoRef.value) return;
  videoRef.value.muted = !videoRef.value.muted;
  isMuted.value = videoRef.value.muted;
};

const toggleFullscreen = () => {
  if (!videoRef.value) return;
  if (document.fullscreenElement) document.exitFullscreen();
  else videoRef.value.requestFullscreen();
};

const cycleSpeed = () => {
  if (!videoRef.value) return;
  const idx = speeds.indexOf(playbackRate.value);
  const next = speeds[(idx + 1) % speeds.length] ?? 1;
  playbackRate.value = next;
  videoRef.value.playbackRate = next;
};

const seek = (event: MouseEvent) => {
  if (!videoRef.value || !duration.value) return;
  const target = event.currentTarget as HTMLElement;
  const rect = target.getBoundingClientRect();
  const ratio = (event.clientX - rect.left) / rect.width;
  videoRef.value.currentTime = Math.min(
    Math.max(0, ratio * duration.value),
    duration.value,
  );
};

const showControls = computed(() => isHovered.value && !isEnded.value);
</script>

<template>
  <!-- Mobile: replace video with simple banner image -->
  <section class="sm:hidden mt-3">
    <NuxtLink to="/products" class="block">
      <img
        src="/images/mobileBanner3.png"
        alt=""
        class="w-full h-[137px] object-cover"
      />
    </NuxtLink>
  </section>

  <!-- Desktop: video banner -->
  <section class="hidden sm:block mt-10">
    <div class="max-w-[1536px] mx-auto px-4 sm:px-6 lg:px-10">
      <div
        class="relative h-[260px] overflow-hidden rounded-[8px] bg-black"
        @mouseenter="isHovered = true"
        @mouseleave="isHovered = false"
      >
        <video
          ref="videoRef"
          src="/images/homeVideo.mp4"
          autoplay
          muted
          playsinline
          class="w-full h-full object-cover"
          @timeupdate="onTimeUpdate"
          @loadedmetadata="onLoadedMetadata"
          @durationchange="onDurationChange"
          @canplay="syncDuration"
          @play="onPlay"
          @pause="onPause"
          @ended="onEnded"
          @click="togglePlay"
        />

        <button
          v-if="showControls"
          type="button"
          aria-label="Play/Pause"
          class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-14 h-14 rounded-full bg-black/30 backdrop-blur-sm flex items-center justify-center hover:bg-black/50 transition"
          @click.stop="togglePlay"
        >
          <i
            v-if="isPlaying"
            class="ri-pause-fill text-white text-[26px] leading-none"
          />
          <i v-else class="ri-play-fill text-white text-[26px] leading-none" />
        </button>

        <button
          v-if="isEnded"
          type="button"
          aria-label="Replay"
          class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-14 h-14 rounded-full flex items-center justify-center hover:opacity-90 transition"
          style="background: #1a4960"
          @click.stop="replay"
        >
          <i class="ri-restart-line text-white text-[24px]" />
        </button>

        <div
          v-show="isHovered"
          dir="ltr"
          class="absolute inset-x-0 bottom-0 px-4 pt-6 pb-3 bg-gradient-to-t from-black/80 to-transparent flex items-center gap-3 text-white text-[12px]"
        >
          <span class="tabular-nums shrink-0">
            {{ formatTime(currentTime) }} / {{ formatTime(duration) }}
          </span>

          <div
            class="flex-1 h-1 bg-white/30 rounded-full cursor-pointer relative"
            @click="seek"
          >
            <div
              class="absolute inset-y-0 left-0 bg-white rounded-full"
              :style="{ width: progressPercent + '%' }"
            ></div>
          </div>

          <button
            type="button"
            aria-label="Fullscreen"
            class="hover:opacity-80 transition-opacity"
            @click.stop="toggleFullscreen"
          >
            <i class="ri-fullscreen-line text-[18px]" />
          </button>

          <button
            type="button"
            class="hover:opacity-80 transition-opacity tabular-nums"
            @click.stop="cycleSpeed"
          >
            {{ playbackRate }}x
          </button>

          <button
            type="button"
            aria-label="Volume"
            class="hover:opacity-80 transition-opacity"
            @click.stop="toggleMute"
          >
            <i
              :class="isMuted ? 'ri-volume-mute-line' : 'ri-volume-up-line'"
              class="text-[18px]"
            />
          </button>
        </div>
      </div>
    </div>
  </section>
</template>
