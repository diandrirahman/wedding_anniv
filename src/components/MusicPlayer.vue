<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'

const props = defineProps({
  config: {
    type: Object,
    required: true,
  },
})

const audioElement = ref(null)
const status = ref('idle')
const reducedMotion = ref(false)

let fadeFrame = 0
let firstInteractionArmed = true
let motionQuery

const isPlaying = computed(() => status.value === 'playing')
const isLoading = computed(() => status.value === 'loading')
const hasError = computed(() => status.value === 'error')

const buttonLabel = computed(() => {
  if (hasError.value) return 'Musik tidak tersedia'
  if (isLoading.value) return `Memuat ${props.config.title}`
  if (isPlaying.value) return `Jeda musik ${props.config.title}`
  return `Putar musik ${props.config.title}`
})

const liveMessage = computed(() => {
  if (hasError.value) return 'Musik tidak dapat dimuat.'
  if (isLoading.value) return 'Musik sedang dimuat.'
  if (isPlaying.value) return `${props.config.title} sedang diputar.`
  if (status.value === 'paused') return 'Musik dijeda.'
  return 'Musik akan dimulai setelah interaksi pertama.'
})

function stopFade() {
  if (fadeFrame) {
    cancelAnimationFrame(fadeFrame)
    fadeFrame = 0
  }
}

function fadeTo(targetVolume, duration, onComplete) {
  const audio = audioElement.value
  if (!audio) return

  stopFade()

  if (duration === 0) {
    audio.volume = targetVolume
    onComplete?.()
    return
  }

  const initialVolume = audio.volume
  const volumeChange = targetVolume - initialVolume
  const startedAt = performance.now()

  function tick(now) {
    const progress = Math.min((now - startedAt) / duration, 1)
    audio.volume = Math.min(1, Math.max(0, initialVolume + volumeChange * progress))

    if (progress < 1) {
      fadeFrame = requestAnimationFrame(tick)
      return
    }

    fadeFrame = 0
    onComplete?.()
  }

  fadeFrame = requestAnimationFrame(tick)
}

function disarmFirstInteraction() {
  if (!firstInteractionArmed) return
  firstInteractionArmed = false
  document.removeEventListener('pointerdown', handleFirstInteraction, true)
  document.removeEventListener('keydown', handleFirstInteraction, true)
}

async function startPlayback() {
  const audio = audioElement.value
  if (!audio || hasError.value) return

  stopFade()
  audio.volume = 0
  status.value = 'loading'

  try {
    await audio.play()
    status.value = 'playing'
    fadeTo(props.config.volume, reducedMotion.value ? 0 : 1200)
  } catch {
    audio.volume = props.config.volume
    status.value = 'paused'
  }
}

function pausePlayback() {
  const audio = audioElement.value
  if (!audio) return

  status.value = 'paused'
  fadeTo(0, reducedMotion.value ? 0 : 400, () => {
    audio.pause()
    audio.volume = props.config.volume
  })
}

function handleFirstInteraction(event) {
  if (!firstInteractionArmed) return
  if (event.target instanceof Element && event.target.closest('.music-player')) return

  if (
    event.type === 'keydown' &&
    ['Alt', 'Control', 'Meta', 'Shift', 'Tab', 'CapsLock'].includes(event.key)
  ) {
    return
  }

  disarmFirstInteraction()
  startPlayback()
}

function togglePlayback() {
  disarmFirstInteraction()

  if (isPlaying.value || isLoading.value) {
    pausePlayback()
    return
  }

  startPlayback()
}

function handleAudioError() {
  stopFade()
  status.value = 'error'
}

function handleMotionPreference(event) {
  reducedMotion.value = event.matches
}

onMounted(() => {
  const audio = audioElement.value
  if (audio) audio.volume = props.config.volume

  motionQuery = window.matchMedia('(prefers-reduced-motion: reduce)')
  reducedMotion.value = motionQuery.matches
  motionQuery.addEventListener('change', handleMotionPreference)

  document.addEventListener('pointerdown', handleFirstInteraction, true)
  document.addEventListener('keydown', handleFirstInteraction, true)
})

onBeforeUnmount(() => {
  disarmFirstInteraction()
  stopFade()
  motionQuery?.removeEventListener('change', handleMotionPreference)
})
</script>

<template>
  <aside class="music-player" :class="{ 'is-playing': isPlaying, 'has-error': hasError }">
    <div class="music-details" aria-hidden="true">
      <strong>{{ config.title }}</strong>
      <span>{{ config.artist }}</span>
    </div>

    <button
      class="music-control"
      type="button"
      :aria-label="buttonLabel"
      :aria-pressed="isPlaying"
      :disabled="hasError"
      @click="togglePlayback"
    >
      <svg v-if="hasError" viewBox="0 0 24 24" aria-hidden="true">
        <path d="M5 5l14 14M9 9v9a3 3 0 1 1-2-2.83V6l10-2v9" />
      </svg>

      <span v-else-if="isLoading" class="music-spinner" aria-hidden="true"></span>

      <svg v-else-if="isPlaying" viewBox="0 0 24 24" aria-hidden="true">
        <path d="M8 6v12M16 6v12" />
      </svg>

      <svg v-else viewBox="0 0 24 24" aria-hidden="true">
        <path d="M9 18V6l10-2v10" />
        <circle cx="6" cy="18" r="3" />
        <circle cx="16" cy="14" r="3" />
      </svg>

      <span class="music-ripple" aria-hidden="true"></span>
    </button>

    <p class="sr-only" aria-live="polite">{{ liveMessage }}</p>

    <audio
      ref="audioElement"
      :src="config.src"
      loop
      preload="metadata"
      @error="handleAudioError"
    ></audio>
  </aside>
</template>

<style scoped>
.music-player {
  position: fixed;
  z-index: 50;
  right: max(1.25rem, env(safe-area-inset-right));
  bottom: max(1.25rem, env(safe-area-inset-bottom));
  display: flex;
  align-items: center;
  gap: 0.7rem;
}

.music-details {
  display: grid;
  min-width: 0;
  padding: 0.52rem 0.9rem;
  color: #f8ecda;
  border: 1px solid rgb(211 170 88 / 35%);
  border-radius: 0.55rem;
  background: rgb(65 39 26 / 92%);
  box-shadow: 0 8px 24px rgb(47 29 20 / 22%);
  opacity: 0;
  transform: translateX(10px);
  transition: opacity 220ms ease, transform 220ms ease;
  pointer-events: none;
}

.music-details strong,
.music-details span {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.music-details strong {
  font-family: "Cormorant Garamond", Georgia, serif;
  font-size: 0.98rem;
  font-weight: 600;
  line-height: 1;
}

.music-details span {
  margin-top: 0.15rem;
  color: rgb(248 236 218 / 72%);
  font-size: 0.58rem;
  letter-spacing: 0.06em;
}

.music-player:hover .music-details,
.music-player:focus-within .music-details,
.music-player.is-playing .music-details {
  opacity: 1;
  transform: none;
}

.music-control {
  position: relative;
  display: grid;
  width: 3.25rem;
  height: 3.25rem;
  flex: 0 0 auto;
  place-items: center;
  color: #f9eddc;
  border: 1px solid #c49a52;
  border-radius: 50%;
  background: linear-gradient(145deg, #5a3926, #3e2519);
  box-shadow:
    0 9px 25px rgb(47 29 20 / 35%),
    inset 0 0 0 4px rgb(255 255 255 / 5%);
  cursor: pointer;
  transition: transform 180ms ease, box-shadow 180ms ease, opacity 180ms ease;
}

.music-control:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow:
    0 12px 28px rgb(47 29 20 / 40%),
    inset 0 0 0 4px rgb(255 255 255 / 7%);
}

.music-control:focus-visible {
  outline: 3px solid rgb(184 138 55 / 42%);
  outline-offset: 4px;
}

.music-control:disabled {
  cursor: not-allowed;
  opacity: 0.58;
}

.music-control svg {
  position: relative;
  z-index: 2;
  width: 1.35rem;
  fill: none;
  stroke: currentColor;
  stroke-width: 1.8;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.music-ripple {
  position: absolute;
  inset: -1px;
  border: 1px solid rgb(184 138 55 / 60%);
  border-radius: inherit;
  opacity: 0;
  pointer-events: none;
}

.is-playing .music-ripple {
  animation: music-pulse 2.2s ease-out infinite;
}

.music-spinner {
  width: 1.15rem;
  height: 1.15rem;
  border: 2px solid rgb(249 237 220 / 30%);
  border-top-color: #f9eddc;
  border-radius: 50%;
  animation: music-spin 700ms linear infinite;
}

.has-error .music-details {
  display: none;
}

@keyframes music-pulse {
  0% { opacity: 0.6; transform: scale(1); }
  75%, 100% { opacity: 0; transform: scale(1.45); }
}

@keyframes music-spin {
  to { transform: rotate(360deg); }
}

@media (max-width: 520px) {
  .music-player {
    right: max(0.9rem, env(safe-area-inset-right));
    bottom: max(0.9rem, env(safe-area-inset-bottom));
  }

  .music-details {
    max-width: 10.5rem;
  }

  .music-player:not(:focus-within):not(.is-playing) .music-details {
    display: none;
  }
}

@media (prefers-reduced-motion: reduce) {
  .music-details,
  .music-control {
    transition: none;
  }

  .music-ripple,
  .music-spinner {
    animation: none;
  }
}
</style>
