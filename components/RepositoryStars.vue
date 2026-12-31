<script setup lang="ts">
const repositories = [
  { name: 'React', repo: 'react/react', stars: 251743 },
  { name: 'Next.js', repo: 'vercel/next.js', stars: 144196 },
  { name: 'Svelte', repo: 'sveltejs/svelte', stars: 90595 },
  { name: 'Astro', repo: 'withastro/astro', stars: 65062 },
  { name: 'Nuxt', repo: 'nuxt/nuxt', stars: 61190 },
  { name: 'Vue 3', repo: 'vuejs/core', stars: 55619 },
  { name: 'Remix', repo: 'remix-run/remix', stars: 33530 },
]

const maxStars = Math.max(...repositories.map(repository => repository.stars))
const format = new Intl.NumberFormat('en-US')
</script>

<template>
  <ul class="repository-stars" role="list" aria-label="GitHub star counts">
    <li v-for="repository in repositories" :key="repository.repo" :class="{ highlighted: repository.name === 'Astro' }">
      <a :href="`https://github.com/${repository.repo}`">{{ repository.name }}</a>
      <span class="track" aria-hidden="true">
        <span class="bar" :style="{ width: `${repository.stars / maxStars * 100}%` }"></span>
      </span>
      <span class="count">{{ format.format(repository.stars) }}</span>
    </li>
  </ul>
</template>

<style scoped>
.repository-stars {
  max-width: 52rem;
  margin: 1.25rem 0;
  padding: 0;
  list-style: none;
}

.repository-stars li {
  display: grid;
  grid-template-columns: 6rem 1fr 5rem;
  align-items: center;
  gap: 1rem;
  padding: .3rem .6rem;
  margin: 0;
}

.repository-stars a {
  justify-self: start;
}

.track, .bar {
  height: .8rem;
  border-radius: .4rem;
}

.track {
  background: #e8edf0;
}

.bar {
  display: block;
  background: #8599a3;
}

.count {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

.highlighted {
  background: #edf4f6;
  border-radius: .3rem;
  font-weight: 700;
}

.highlighted .bar {
  background: #426979;
}
</style>
