<script setup>
defineProps({
  src: { type: String, default: '' },
  alt: { type: String, required: true },
  label: { type: String, default: 'Tambahkan foto' },
  eager: { type: Boolean, default: false },
})
</script>

<template>
  <figure class="photo-frame">
    <div class="tape" aria-hidden="true"></div>
    <img v-if="src" :src="src" :alt="alt" :loading="eager ? 'eager' : 'lazy'" />
    <div v-else class="photo-placeholder" role="img" :aria-label="`${label}: ${alt}`">
      <svg viewBox="0 0 64 64" aria-hidden="true">
        <path d="M12 15h40a5 5 0 0 1 5 5v28a5 5 0 0 1-5 5H12a5 5 0 0 1-5-5V20a5 5 0 0 1 5-5Z" />
        <circle cx="22" cy="27" r="5" />
        <path d="m10 48 14-14 10 9 7-7 13 12" />
      </svg>
      <span>{{ label }}</span>
    </div>
  </figure>
</template>
