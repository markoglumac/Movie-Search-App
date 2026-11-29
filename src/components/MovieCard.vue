<script setup lang="ts">
import { computed } from 'vue'
import { RouterLink } from 'vue-router'
import type { Movie } from '@/services/tmdb'
import { getPosterUrl } from '@/services/tmdb'
import { useFavoritesStore } from '@/stores/favorites'
import AppIcon from './AppIcon.vue'

const props = defineProps<{ movie: Movie }>()

const favoritesStore = useFavoritesStore()

const isFavorite = computed(() => favoritesStore.isFavorite(props.movie.id))
const year = computed(() => props.movie.release_date?.slice(0, 4) || null)
const rating = computed(() =>
  props.movie.vote_average ? props.movie.vote_average.toFixed(1) : null,
)
</script>

<template>
  <article class="movie-card">
    <RouterLink :to="`/movie/${movie.id}`" class="card-link">
      <div class="poster-frame">
        <img
          v-if="movie.poster_path"
          :src="getPosterUrl(movie.poster_path)"
          alt=""
          class="poster"
          loading="lazy"
          decoding="async"
        />
        <div v-else class="poster-empty">
          <AppIcon name="film" :size="24" />
        </div>
      </div>
      <h3 class="title">{{ movie.title }}</h3>
      <p class="meta">
        <span v-if="year">{{ year }}</span>
        <span v-if="rating" class="rating" :aria-label="`Rated ${rating} out of 10`">
          <AppIcon name="star" :size="12" filled />
          {{ rating }}
        </span>
      </p>
    </RouterLink>

    <button
      type="button"
      class="favorite-btn"
      :class="{ active: isFavorite }"
      :aria-label="isFavorite ? `Remove ${movie.title} from favorites` : `Save ${movie.title}`"
      :aria-pressed="isFavorite"
      @click="favoritesStore.toggleFavorite(movie)"
    >
      <AppIcon name="bookmark" :size="16" :filled="isFavorite" />
    </button>
  </article>
</template>

<style scoped lang="scss">
.movie-card {
  position: relative;
}

.card-link {
  display: block;
  color: inherit;
  text-decoration: none;
  border-radius: $radius-md;

  &:focus-visible {
    outline-offset: 4px;
  }
}

.poster-frame {
  position: relative;
  aspect-ratio: 2 / 3;
  overflow: hidden;
  border-radius: $radius-md;
  background: $bg-secondary;

  // hairline ring sits above the image so dark posters keep an edge
  &::after {
    content: '';
    position: absolute;
    inset: 0;
    border-radius: inherit;
    box-shadow: inset 0 0 0 1px $border;
    pointer-events: none;
  }
}

.poster {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 400ms $ease-out;

  .card-link:hover & {
    transform: scale(1.03);
  }
}

.poster-empty {
  display: grid;
  place-items: center;
  height: 100%;
  color: $text-muted;
}

.title {
  margin-top: 12px;
  font-size: $font-size-md;
  font-weight: 500;
  line-height: 1.35;
  color: $text-primary;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.meta {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-top: 2px;
  font-size: $font-size-sm;
  color: $text-muted;
  font-variant-numeric: tabular-nums;
}

.rating {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  color: $text-secondary;

  svg {
    color: $accent;
  }
}

.favorite-btn {
  position: absolute;
  top: 8px;
  right: 8px;
  display: grid;
  place-items: center;
  width: 36px;
  height: 36px;
  padding: 0;
  border: none;
  border-radius: $radius-full;
  background: rgba(0, 0, 0, 0.55);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  color: #fff;
  cursor: pointer;
  opacity: 0;
  transform: translateY(-2px);
  transition:
    opacity $duration-base $ease-out,
    transform $duration-base $ease-out,
    background-color $duration-fast;

  &:hover {
    background: rgba(0, 0, 0, 0.75);
  }

  .movie-card:hover &,
  &:focus-visible,
  .card-link:focus-visible + &,
  &.active {
    opacity: 1;
    transform: none;
  }

  &.active {
    color: $accent;
  }

  @media (hover: none) {
    opacity: 1;
    transform: none;
  }
}
</style>
