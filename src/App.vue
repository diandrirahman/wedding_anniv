<script setup>
import { onBeforeUnmount, onMounted } from 'vue'
import { anniversaryData as data } from './data/anniversary'
import OrnamentDivider from './components/OrnamentDivider.vue'
import PhotoFrame from './components/PhotoFrame.vue'
import TimelineIcon from './components/TimelineIcon.vue'
import MusicPlayer from './components/MusicPlayer.vue'
import FamilyMemoryCard from './components/FamilyMemoryCard.vue'

let observer

onMounted(() => {
  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  const elements = document.querySelectorAll('[data-reveal]')

  if (reduceMotion || !('IntersectionObserver' in window)) {
    elements.forEach((element) => element.classList.add('is-visible'))
    return
  }

  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible')
          observer.unobserve(entry.target)
        }
      })
    },
    { threshold: 0.14 },
  )

  elements.forEach((element) => observer.observe(element))
})

onBeforeUnmount(() => observer?.disconnect())
</script>

<template>
  <main class="page-shell">
    <section class="hero-section" aria-labelledby="hero-title">
      <div class="hero-decoration hero-decoration-left" aria-hidden="true"></div>
      <div class="hero-copy" data-reveal>
        <div class="tiny-heart-mark" aria-hidden="true">
          <span></span><i>♡</i><span></span>
        </div>
        <p class="eyebrow">{{ data.couple.label }}</p>
        <h1 id="hero-title">{{ data.couple.title }}</h1>
        <p class="script-title">{{ data.couple.names }}</p>
        <OrnamentDivider />
        <p class="hero-dedication">{{ data.couple.dedication }}</p>
        <svg class="hero-flourish" viewBox="0 0 150 30" aria-hidden="true">
          <path d="M4 18c26 0 37-12 64-12 25 0 31 14 60 14M25 15c2-8 8-12 14-15M36 11c-3-7 0-10 2-11M51 8c-1 7 2 12 8 16M111 17c5-7 11-10 22-8" />
        </svg>
      </div>

      <div class="hero-photo-wrap" data-reveal>
        <div class="hero-photo">
          <img
            v-if="data.couple.heroPhoto"
            :src="data.couple.heroPhoto"
            alt="Ayah dan Ibu berjalan bersama"
            fetchpriority="high"
          />
          <div v-else class="hero-placeholder" role="img" aria-label="Placeholder foto utama Ayah dan Ibu">
            <svg viewBox="0 0 86 86" aria-hidden="true">
              <circle cx="32" cy="29" r="11" /><circle cx="57" cy="29" r="11" />
              <path d="M13 73c1-20 8-31 19-31s18 11 19 31M38 73c1-20 8-31 19-31s17 11 18 31" />
            </svg>
            <span>Foto utama Ayah & Ibu</span>
          </div>
        </div>
      </div>
    </section>

    <section class="story-section section-pad" aria-labelledby="story-title">
      <div class="story-photo" data-reveal>
        <PhotoFrame :src="data.story.photo" alt="Foto awal perjalanan Ayah dan Ibu" />
        <div class="pressed-flower" aria-hidden="true">✣</div>
      </div>
      <div class="story-copy" data-reveal>
        <h2 id="story-title">{{ data.story.title }}</h2>
        <OrnamentDivider />
        <div class="story-paragraphs">
          <p v-for="paragraph in data.story.paragraphs" :key="paragraph">{{ paragraph }}</p>
        </div>
      </div>
    </section>

    <section class="timeline-section section-pad" aria-labelledby="timeline-title">
      <header class="section-heading" data-reveal>
        <h2 id="timeline-title"><span></span>Perjalanan Cinta<span></span></h2>
        <p aria-hidden="true">♥</p>
      </header>

      <ol class="timeline-grid">
        <li v-for="(item, index) in data.timeline" :key="item.title" data-reveal :style="`--delay: ${index * 80}ms`">
          <div class="timeline-icon"><TimelineIcon :icon="item.icon" /></div>
          <h3>{{ item.title }}</h3>
          <p>{{ item.description }}</p>
          <strong>{{ item.period }}</strong>
          <span class="timeline-heart" aria-hidden="true">♥</span>
        </li>
      </ol>
    </section>

    <section class="family-memories-section section-pad" aria-labelledby="family-memories-title">
      <header class="section-heading family-memories-heading" data-reveal>
        <h2 id="family-memories-title">{{ data.familyMemories.title }}</h2>
        <OrnamentDivider />
        <p>{{ data.familyMemories.intro }}</p>
      </header>

      <div class="family-memories-grid">
        <FamilyMemoryCard
          v-for="(memory, index) in data.familyMemories.items"
          :key="memory.src"
          :item="memory"
          :style="`--delay: ${index * 80}ms`"
          data-reveal
        />
      </div>
    </section>

    <section class="gallery-section section-pad" aria-labelledby="gallery-title">
      <header class="section-heading gallery-heading" data-reveal>
        <h2 id="gallery-title">Galeri Kenangan</h2>
        <OrnamentDivider />
      </header>

      <div class="gallery-grid">
        <PhotoFrame
          v-for="(photo, index) in data.gallery"
          :key="photo.alt"
          :src="photo.src"
          :alt="photo.alt"
          :class="photo.tilt"
          :style="`--delay: ${index * 100}ms`"
          data-reveal
        />
      </div>
    </section>

    <section class="gratitude-section section-pad" aria-labelledby="gratitude-title">
      <img class="botanical botanical-left" src="/decor/botanical-corner.svg" alt="" aria-hidden="true" />
      <div class="gratitude-copy" data-reveal>
        <h2 id="gratitude-title">{{ data.gratitude.title }}</h2>
        <OrnamentDivider />
        <div>
          <p v-for="paragraph in data.gratitude.paragraphs" :key="paragraph">{{ paragraph }}</p>
        </div>
        <strong>{{ data.gratitude.signature }}</strong>
      </div>

      <blockquote data-reveal>
        <div class="paperclip" aria-hidden="true">♡</div>
        <p>{{ data.gratitude.quote }}</p>
        <span class="dried-sprig" aria-hidden="true">⌇</span>
      </blockquote>
    </section>

    <section class="closing-section" aria-labelledby="closing-title">
      <div data-reveal>
        <h2 id="closing-title">{{ data.closing.title }}</h2>
        <OrnamentDivider />
        <p>{{ data.closing.subtitle }}</p>
      </div>
    </section>

    <footer>
      <span aria-hidden="true">♥</span>
      {{ data.closing.footer }}
      <span aria-hidden="true">♥</span>
    </footer>

    <MusicPlayer :config="data.music" />
  </main>
</template>
