<script setup lang="ts">
import { ecosystem } from './ecosystem'

defineProps<{ category: keyof typeof ecosystem }>()

const iconBase = `${import.meta.env.BASE_URL}ecosystem/`
</script>

<template>
  <ul class="ecosystem-gallery" role="list">
    <li v-for="entry in ecosystem[category]" :key="entry.name">
      <a :href="`https://docs.astro.build/en/${entry.page}/`">
        <img :src="`${iconBase}${entry.icon}.svg`" alt="">
        <span>
          <strong>{{ entry.name }}</strong>
          <small>{{ entry.detail }}</small>
        </span>
      </a>
    </li>
  </ul>
</template>

<style scoped>
.ecosystem-gallery {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: .65rem;
  margin: 1.25rem 0;
  padding: 0;
  list-style: none;
}

.ecosystem-gallery li {
  margin: 0;
}

.ecosystem-gallery a {
  display: flex;
  align-items: center;
  gap: .65rem;
  height: 100%;
  min-height: 3.5rem;
  padding: .5rem .65rem;
  border: 1px solid #dce4e8;
  border-radius: .4rem;
  text-decoration: none;
  overflow-wrap: anywhere;
}

.ecosystem-gallery img {
  width: 2.1rem;
  height: 2.1rem;
  flex: none;
  padding: .25rem;
  border-radius: 50%;
  background: #20272b;
  object-fit: contain;
}

.ecosystem-gallery small {
  display: block;
  line-height: 1.25;
}
</style>
