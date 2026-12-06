<template>
  <section class="partners">
    <h2>Our Partners</h2>

    <div class="partners-wrapper">
      <div class="partners-track">
        <div v-for="group in 2" :key="group" class="partners-group">
          <a v-for="partner in partners" :key="partner.name" :href="partner.link" target="_blank" rel="noopener noreferrer" class="partner-card">
            <img :src="partner.logo" :alt="partner.name" loading="lazy">
            <h3>{{ partner.name }}</h3>
            <p>{{ partner.description }}</p>
          </a>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const partners = [
  { name: 'ItzSumedh Legacy', logo: '/assets/partners/itzsumedhlegacy.png', link: 'https://discord.gg/j2ZYaGzdkE', description: 'A home of well-known creators and designers.' },
  { name: 'SyanicXD', logo: '/assets/partners/syanicxd.png', link: 'https://youtube.com/@SyanicXD', description: 'Minecraft Content Creator & Backend Developer' },
  { name: 'GPLinks', logo: '/assets/partners/gplinks.png', link: 'https://gplinks.com/ref/101561592048621213726', description: 'Turn your traffic into profit easily with GPLinks.' },
  { name: 'Rumble Capes', logo: '/assets/partners/rumblecapes.png', link: 'https://github.com/Rumble-Capes', description: 'Legacy cape provider, now part of PiCapes.' },
  { name: 'Alpha White', logo: '/assets/partners/alphawhite.png', link: 'https://youtube.com/@AlphaWhite', description: 'Minecraft Creator that makes Quality videos.' }
]
</script>

<style scoped>
.partners { padding: 3rem 0 2rem; text-align: center; }
.partners h2 { margin: 0 0 2rem !important; padding: 0 !important; border: none !important; font-size: 2rem; font-weight: 700; }
.partners-wrapper { overflow: hidden; padding: 0 1rem 1rem; mask-image: linear-gradient(to right, transparent, white 10%, white 90%, transparent); -webkit-mask-image: linear-gradient(to right, transparent, white 10%, white 90%, transparent); }
.partners-track { display: flex; width: max-content; will-change: transform; animation: partners-scroll 35s linear infinite !important; }
.partners-group { display: flex; flex-shrink: 0; gap: 1.25rem; padding-right: 1.25rem; }
@media (hover: hover) {
  .partners-wrapper:hover .partners-track { animation-play-state: paused !important; }
}
.partners-wrapper:has(.partner-card:focus-visible) .partners-track { animation-play-state: paused !important; }
.partner-card { display: flex; flex: 0 0 240px; flex-direction: column; align-items: center; box-sizing: border-box; min-height: 230px; padding: 1.4rem; border-radius: 16px; background: var(--vp-c-bg-soft); color: inherit !important; text-decoration: none; transition: transform .2s ease; }
.partner-card img { width: 64px; height: 64px; margin-bottom: 1rem; border-radius: 50%; object-fit: contain; }
.partner-card h3 { margin: 0 0 .5rem; font-size: 1rem; font-weight: 600; }
.partner-card p { margin: 0; color: var(--vp-c-text-2); font-size: .9rem; line-height: 1.5; }
@keyframes partners-scroll { to { transform: translateX(-50%); } }
@media (max-width: 768px) { .partners { padding: 2.5rem 0 1.5rem; } .partners h2 { font-size: 1.75rem; margin-bottom: 1.5rem !important; } .partner-card { flex-basis: 210px; min-height: 220px; padding: 1.1rem; } .partner-card img { width: 56px; height: 56px; } }
</style>
