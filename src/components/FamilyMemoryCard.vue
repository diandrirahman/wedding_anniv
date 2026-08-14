<script setup>
defineProps({
  item: {
    type: Object,
    required: true,
  },
})
</script>

<template>
  <figure class="family-memory-card" :class="`is-${item.orientation}`">
    <div class="family-memory-tape" aria-hidden="true"></div>
    <div class="family-memory-photo">
      <img :src="item.src" :alt="item.alt" loading="lazy" decoding="async" />
    </div>
    <figcaption>{{ item.caption }}</figcaption>
  </figure>
</template>

<style scoped>
.family-memory-card {
  position: relative;
  margin: 0;
  padding: clamp(.5rem, .9vw, .75rem);
  color: #4f3324;
  background: #f5eddf;
  border: 1px solid rgb(121 83 47 / 24%);
  border-radius: .4rem;
  box-shadow: 0 10px 25px rgb(66 39 23 / 16%), inset 0 0 0 4px rgb(255 255 255 / 38%);
}

.family-memory-photo {
  overflow: hidden;
  background: #d6c8b5;
}

.is-landscape .family-memory-photo {
  aspect-ratio: 4 / 3;
}

.is-portrait .family-memory-photo {
  aspect-ratio: 4 / 5;
}

.family-memory-photo img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.family-memory-tape {
  position: absolute;
  z-index: 1;
  top: -.62rem;
  left: 50%;
  width: clamp(4.6rem, 8vw, 6.7rem);
  height: 1.35rem;
  background: rgb(213 191 151 / 72%);
  box-shadow: 0 1px 2px rgb(65 39 26 / 12%);
  transform: translateX(-50%) rotate(-3deg);
}

figcaption {
  padding: .72rem .3rem .08rem;
  font-family: "Cormorant Garamond", Georgia, serif;
  font-size: clamp(1rem, 1.65vw, 1.24rem);
  font-weight: 600;
  line-height: 1.1;
  text-align: center;
}
</style>
