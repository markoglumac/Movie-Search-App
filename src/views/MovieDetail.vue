<script setup lang="ts">
import { computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { getPosterUrl, getBackdropUrl } from '@/services/tmdb'
import { useFavoritesStore } from '@/stores/favorites'
import { useMovieDetail } from '@/composables/useMovieDetail'
import AppIcon from '@/components/AppIcon.vue'

const route = useRoute()
const router = useRouter()
const favoritesStore = useFavoritesStore()

const { movie, isLoading, error } = useMovieDetail(Number(route.params.id))

const isFavorite = computed(() => (movie.value ? favoritesStore.isFavorite(movie.value.id) : false))
const backdrop = computed(() => getBackdropUrl(movie.value?.backdrop_path ?? null))
const year = computed(() => movie.value?.release_date?.slice(0, 4) || null)

const releaseDate = computed(() => {
  const d = movie.value?.release_date
  if (!d) return null
  // parse as local midnight; a bare YYYY-MM-DD is treated as UTC and can shift a day
  return new Date(`${d}T00:00:00`).toLocaleDateString(undefined, {
    day: 'numeric',
    month: 'long',
    year: 'numeric',
  })
})

const runtime = computed(() => {
  const mins = movie.value?.runtime
  if (!mins) return null
  const h = Math.floor(mins / 60)
  const m = mins % 60
  return h ? `${h}h ${m}m` : `${m}m`
})

const rating = computed(() =>
  movie.value?.vote_average ? movie.value.vote_average.toFixed(1) : null,
)

// history.back() leaves the site if the user landed here directly
function goBack() {
  if (window.history.state?.back) router.back()
  else router.push('/')
}
</script>

<template>
  <main class="detail-page">
    <div v-if="backdrop" class="backdrop" aria-hidden="true">
      <img :src="backdrop" alt="" />
    </div>

    <div class="detail-inner">
      <button type="button" class="back-btn" @click="goBack">
        <AppIcon name="chevron-left" />
        Back
      </button>

      <div v-if="isLoading" class="detail" aria-busy="true" aria-label="Loading movie">
        <div class="sk sk-poster"></div>
        <div>
          <div class="sk sk-line" style="width: 20%"></div>
          <div class="sk sk-title"></div>
          <div class="sk sk-line" style="width: 40%"></div>
          <div class="sk sk-line" style="width: 90%; margin-top: 40px"></div>
          <div class="sk sk-line" style="width: 85%"></div>
          <div class="sk sk-line" style="width: 60%"></div>
        </div>
      </div>

      <div v-else-if="error" class="error" role="alert">
        <p class="error-title">Couldn’t load this movie</p>
        <p class="error-text">{{ error }}</p>
      </div>

      <article v-else-if="movie" class="detail">
        <div class="poster-col">
          <div class="poster-frame">
            <img
              v-if="movie.poster_path"
              :src="getPosterUrl(movie.poster_path)"
              :alt="`Poster for ${movie.title}`"
              class="poster"
            />
            <div v-else class="poster-empty">
              <AppIcon name="film" :size="32" />
            </div>
          </div>
        </div>

        <div class="info-col">
          <p class="eyebrow">
            <span v-if="year">{{ year }}</span>
            <span v-if="runtime">{{ runtime }}</span>
            <span v-if="movie.genres.length">{{
              movie.genres
                .slice(0, 3)
                .map((g) => g.name)
                .join(', ')
            }}</span>
          </p>

          <h1 class="title">{{ movie.title }}</h1>
          <p v-if="movie.tagline" class="tagline">{{ movie.tagline }}</p>

          <div class="actions">
            <button
              type="button"
              class="save-btn"
              :class="{ active: isFavorite }"
              :aria-pressed="isFavorite"
              @click="favoritesStore.toggleFavorite(movie!)"
            >
              <AppIcon name="bookmark" :filled="isFavorite" />
              {{ isFavorite ? 'Saved' : 'Save to favorites' }}
            </button>

            <p v-if="rating" class="score" :aria-label="`Rated ${rating} out of 10`">
              <AppIcon name="star" :size="18" filled />
              <strong>{{ rating }}</strong>
              <span>/ 10</span>
            </p>
          </div>

          <section v-if="movie.overview" class="block">
            <h2 class="block-title">Overview</h2>
            <p class="overview">{{ movie.overview }}</p>
          </section>

          <section class="block">
            <h2 class="block-title">Details</h2>
            <dl class="facts">
              <div>
                <dt>Released</dt>
                <dd>{{ releaseDate ?? 'Unknown' }}</dd>
              </div>
              <div v-if="runtime">
                <dt>Runtime</dt>
                <dd>{{ runtime }}</dd>
              </div>
              <div>
                <dt>Status</dt>
                <dd>{{ movie.status }}</dd>
              </div>
              <div v-if="movie.genres.length">
                <dt>Genres</dt>
                <dd>{{ movie.genres.map((g) => g.name).join(', ') }}</dd>
              </div>
            </dl>
          </section>
        </div>
      </article>
    </div>
  </main>
</template>

<style scoped lang="scss">
.detail-page {
  position: relative;
  isolation: isolate;
}

.backdrop {
  position: absolute;
  inset: 0 0 auto;
  z-index: -1;
  height: 560px;
  overflow: hidden;

  img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center 25%;
    opacity: 0.35;
  }

  &::after {
    content: '';
    position: absolute;
    inset: 0;
    background:
      linear-gradient(to bottom, rgba($bg-primary, 0.3) 0%, $bg-primary 100%),
      linear-gradient(to right, rgba($bg-primary, 0.6) 0%, transparent 60%);
  }

  @include screenSize768 {
    height: 360px;
  }
}

.detail-inner {
  @include container;
  padding-top: 24px;
}

.back-btn {
  @include button-ghost;
  height: 36px;
  margin-left: -12px;
  padding: 0 12px 0 8px;
  gap: 4px;
  margin-bottom: 40px;

  @include screenSize480 {
    margin-bottom: 24px;
  }
}

.detail {
  display: grid;
  grid-template-columns: 280px minmax(0, 1fr);
  gap: 56px;
  align-items: start;

  @include screenSize1024 {
    grid-template-columns: 220px minmax(0, 1fr);
    gap: 40px;
  }

  @include screenSize768 {
    grid-template-columns: 1fr;
    gap: 28px;
  }
}

.poster-col {
  @include screenSize768 {
    width: 180px;
  }
}

.poster-frame {
  position: relative;
  aspect-ratio: 2 / 3;
  overflow: hidden;
  border-radius: $radius-lg;
  background: $bg-secondary;
  box-shadow: 0 24px 48px -16px rgba(0, 0, 0, 0.7);

  &::after {
    content: '';
    position: absolute;
    inset: 0;
    border-radius: inherit;
    box-shadow: inset 0 0 0 1px $border;
  }
}

.poster {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.poster-empty {
  display: grid;
  place-items: center;
  height: 100%;
  color: $text-muted;
}

.info-col {
  padding-top: 8px;

  @include screenSize768 {
    padding-top: 0;
  }
}

.eyebrow {
  display: flex;
  flex-wrap: wrap;
  font-size: $font-size-md;
  color: $text-secondary;
  font-variant-numeric: tabular-nums;

  span + span::before {
    content: '·';
    margin: 0 8px;
    color: $text-muted;
  }
}

.title {
  margin-top: 8px;
  font-size: clamp(32px, 5vw, 52px);
  font-weight: 600;
  line-height: 1.05;
  letter-spacing: -0.035em;
  text-wrap: balance;
}

.tagline {
  margin-top: 12px;
  font-size: $font-size-lg;
  color: $text-secondary;
  text-wrap: pretty;
}

.actions {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 24px;
  margin-top: 28px;
}

.save-btn {
  @include button-primary;
  height: 44px;
  padding: 0 18px;

  &.active {
    background: $bg-elevated;
    border-color: $border-strong;
    color: $text-primary;

    svg {
      color: $accent;
    }

    &:hover {
      background: $bg-hover;
    }
  }
}

.score {
  display: flex;
  align-items: center;
  gap: 6px;
  font-variant-numeric: tabular-nums;

  svg {
    color: $accent;
  }

  strong {
    font-size: $font-size-xl;
    font-weight: 600;
  }

  span {
    font-size: $font-size-md;
    color: $text-muted;
  }
}

.block {
  margin-top: 48px;
  max-width: 68ch;

  @include screenSize480 {
    margin-top: 36px;
  }
}

.block-title {
  margin-bottom: 12px;
  font-size: $font-size-md;
  font-weight: 600;
  color: $text-primary;
}

.overview {
  font-size: 17px;
  line-height: 1.65;
  color: $text-secondary;
  text-wrap: pretty;
}

.facts {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  border-top: 1px solid $border;

  > div {
    padding: 14px 0;
    border-bottom: 1px solid $border;
  }

  dt {
    font-size: $font-size-sm;
    color: $text-muted;
  }

  dd {
    margin-top: 2px;
    font-size: $font-size-md;
    color: $text-primary;
  }

  @include screenSize480 {
    grid-template-columns: 1fr;
  }
}

.error {
  max-width: 560px;
  padding: 24px;
  border: 1px solid rgba($error, 0.25);
  border-radius: $radius-lg;
  background: rgba($error, 0.06);
}

.error-title {
  font-weight: 500;
}

.error-text {
  margin-top: 2px;
  font-size: $font-size-md;
  color: $text-secondary;
}

// loading skeleton
@keyframes pulse {
  50% {
    opacity: 0.5;
  }
}

.sk {
  border-radius: $radius-sm;
  background: $bg-elevated;
  animation: pulse 1.6s ease-in-out infinite;
}

.sk-poster {
  aspect-ratio: 2 / 3;
  border-radius: $radius-lg;

  @include screenSize768 {
    width: 180px;
  }
}

.sk-title {
  height: 44px;
  width: 70%;
  margin: 14px 0 16px;
}

.sk-line {
  height: 14px;
  margin-top: 10px;
}
</style>
