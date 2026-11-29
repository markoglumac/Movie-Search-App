<script setup lang="ts">
import type { Movie } from '@/services/tmdb'
import MovieCard from './MovieCard.vue'
import SkeletonCard from '@/components/SkeletonCard.vue'

defineProps<{
  movies: Movie[]
  loading?: boolean
  skeletonCount?: number
}>()
</script>

<template>
  <div v-if="loading" class="grid" aria-busy="true" aria-label="Loading movies">
    <SkeletonCard v-for="n in skeletonCount ?? 10" :key="n" />
  </div>

  <div v-else-if="movies.length === 0" class="empty">
    <slot name="empty">
      <p class="empty-title">No movies found</p>
      <p class="empty-text">Try a different title or check the spelling.</p>
    </slot>
  </div>

  <ul v-else class="grid">
    <li v-for="movie in movies" :key="movie.id">
      <MovieCard :movie="movie" />
    </li>
  </ul>
</template>

<style scoped lang="scss">
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(176px, 1fr));
  gap: 36px 20px;

  @include screenSize768 {
    grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
    gap: 28px 16px;
  }

  @include screenSize480 {
    grid-template-columns: repeat(2, 1fr);
    gap: 24px 12px;
  }
}

.empty {
  padding: 80px 0;
  text-align: center;
}

.empty-title {
  font-size: $font-size-lg;
  font-weight: 500;
  color: $text-primary;
}

.empty-text {
  margin-top: 4px;
  font-size: $font-size-md;
  color: $text-secondary;
}
</style>
