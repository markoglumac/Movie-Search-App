<script setup lang="ts">
import { RouterLink } from 'vue-router'
import { useFavoritesStore } from '@/stores/favorites'
import MovieGrid from '@/components/MovieGrid.vue'
import AppIcon from '@/components/AppIcon.vue'

const favoritesStore = useFavoritesStore()
</script>

<template>
  <main class="favorites-page">
    <header class="page-head">
      <h1 class="page-title">Favorites</h1>
      <p v-if="favoritesStore.count" class="page-meta">
        {{ favoritesStore.count }} {{ favoritesStore.count === 1 ? 'movie' : 'movies' }}
      </p>
    </header>

    <div v-if="favoritesStore.count === 0" class="empty">
      <div class="empty-icon">
        <AppIcon name="bookmark" :size="20" />
      </div>
      <p class="empty-title">No favorites yet</p>
      <p class="empty-text">Save movies with the bookmark button and they’ll show up here.</p>
      <RouterLink to="/" class="browse-btn">Browse movies</RouterLink>
    </div>

    <MovieGrid v-else :movies="favoritesStore.favorites" />
  </main>
</template>

<style scoped lang="scss">
.favorites-page {
  @include container;
}

.page-head {
  display: flex;
  align-items: baseline;
  gap: 12px;
  padding-top: 64px;
  padding-bottom: 32px;

  @include screenSize768 {
    padding-top: 40px;
    padding-bottom: 24px;
  }
}

.page-title {
  font-size: $font-size-3xl;
  font-weight: 600;
  line-height: 1.1;
  letter-spacing: -0.03em;

  @include screenSize480 {
    font-size: 32px;
  }
}

.page-meta {
  font-size: $font-size-md;
  color: $text-muted;
}

.empty {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 72px 24px;
  border: 1px dashed $border-strong;
  border-radius: $radius-lg;
  text-align: center;
}

.empty-icon {
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  margin-bottom: 16px;
  border-radius: $radius-full;
  background: $bg-elevated;
  color: $text-secondary;
}

.empty-title {
  font-weight: 500;
}

.empty-text {
  max-width: 36ch;
  margin-top: 4px;
  font-size: $font-size-md;
  color: $text-secondary;
}

.browse-btn {
  @include button-primary;
  margin-top: 24px;
}
</style>
