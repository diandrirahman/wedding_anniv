<script setup>
defineProps({ icon: { type: String, required: true } })
</script>

<template>
  <svg v-if="icon === 'home'" viewBox="0 0 32 32" aria-hidden="true">
    <path d="m5 15 11-9 11 9v12H5V15Z" />
    <path d="M12 27v-8h8v8M3 16 16 5l13 11" />
  </svg>
  <svg v-else-if="icon === 'couple'" viewBox="0 0 32 32" aria-hidden="true">
    <circle cx="10" cy="8" r="3" /><circle cx="22" cy="8" r="3" />
    <path d="M5 27v-9c0-4 2-6 5-6s5 2 5 6v9M17 27v-9c0-4 2-6 5-6s5 2 5 6v9M10 17v10M22 17v10" />
  </svg>
  <svg v-else-if="icon === 'heart'" viewBox="0 0 32 32" aria-hidden="true">
    <path d="M16 27S5 20 5 12c0-4 3-7 7-7 2 0 4 1 4 3 1-2 3-3 5-3 4 0 7 3 7 7 0 8-12 15-12 15Z" />
  </svg>
  <svg v-else viewBox="0 0 32 32" aria-hidden="true">
    <path d="M10 22S3 18 3 12c0-3 2-5 5-5 2 0 3 1 4 3 1-2 2-3 4-3 3 0 5 2 5 5 0 5-7 10-11 10Z" />
    <path d="M22 27s-6-4-6-9c0-3 2-5 5-5 1 0 3 1 3 2 1-1 2-2 4-2 2 0 4 2 4 5 0 5-6 9-10 9Z" />
  </svg>
</template>
