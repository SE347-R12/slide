<script setup>
import { useSlideContext } from '@slidev/client'

const { $page } = useSlideContext()
</script>

<template>
  <Pagination v-if="$page > 1" />
</template>
