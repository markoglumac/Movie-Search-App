<script setup lang="ts">
import { computed, ref } from 'vue'
import { onKeyStroke } from '@vueuse/core'
import { useMovies } from '@/composables/useMovies'
import MovieGrid from '@/components/MovieGrid.vue'
import PaginationBar from '@/components/PaginationBar.vue'
import AppIcon from '@/components/AppIcon.vue'

const {
  query,
  movies,
  isLoading,
  error,
  isSearching,
  currentPage,
  totalPages,
  totalResults,
  onPageChange,
} = useMovies()

const searchInput = ref<HTMLInputElement | null>(null)

// "/" focuses search from anywhere on the page, like most search-first products
onKeyStroke('/', (e) => {
  const target = e.target as HTMLElement
  if (target.closest('input, textarea, [contenteditable]')) return
  e.preventDefault()
  searchInput.value?.focus()
})

function clearSearch() {
  query.value = ''
  searchInput.value?.focus()
}

const heading = computed(() => (isSearching.value ? 'Results' : 'Trending this week'))

const summary = computed(() => {
  if (isLoading.value || error.value) return ''
  if (isSearching.value) {
    const n = totalResults.value
    return `${n.toLocaleString()} ${n === 1 ? 'match' : 'matches'} for “${query.value.trim()}”`
  }
  return totalPages.value > 1
    ? `Page ${currentPage.value} of ${Math.min(totalPages.value, 500)}`
    : ''
})
</script>

<template>
  <main class="home">
    <section class="intro">
      <h1 class="headline">Find a movie</h1>
      <p class="lede">Search by title, or browse what people are watching this week.</p>

      <div class="search" role="search">
        <label for="movie-search" class="visually-hidden">Search movies by title</label>
        <AppIcon name="search" :size="18" class="search-icon" />
        <input
          id="movie-search"
          ref="searchInput"
          v-model="query"
          class="search-input"
          type="search"
          placeholder="Search movies"
          autocomplete="off"
          spellcheck="false"
          enterkeyhint="search"
        />
        <button
          v-if="query"
          type="button"
          class="search-clear"
          aria-label="Clear search"
          @click="clearSearch"
        >
          <AppIcon name="x" :size="16" />
        </button>
        <kbd v-else class="search-hint" aria-hidden="true">/</kbd>
      </div>
    </section>

    <section class="results" aria-labelledby="results-heading">
      <header class="results-head">
        <h2 id="results-heading" class="results-title">{{ heading }}</h2>
        <p class="results-summary" aria-live="polite">{{ summary }}</p>
      </header>

      <div v-if="error" class="error" role="alert">
        <p class="error-title">Couldn’t load movies</p>
        <p class="error-text">{{ error }}</p>
        <button type="button" class="retry" @click="onPageChange(currentPage)">Try again</button>
      </div>

      <template v-else>
        <MovieGrid :movies="movies" :loading="isLoading" :skeleton-count="20" />
        <PaginationBar
          v-if="!isLoading"
          :current-page="currentPage"
          :total-pages="totalPages"
          @page-change="onPageChange"
        />
      </template>
    </section>
  </main>
</template>

<style scoped lang="scss">
.visually-hidden {
  @include visually-hidden;
}

.intro {
  @include container;
  padding-top: 64px;
  padding-bottom: 48px;

  @include screenSize768 {
    padding-top: 40px;
    padding-bottom: 32px;
  }
}

.headline {
  font-size: $font-size-3xl;
  font-weight: 600;
  line-height: 1.1;
  letter-spacing: -0.03em;

  @include screenSize480 {
    font-size: 32px;
  }
}

.lede {
  margin-top: 8px;
  font-size: $font-size-lg;
  color: $text-secondary;
}

.search {
  position: relative;
  max-width: 560px;
  margin-top: 28px;
}

.search-icon {
  position: absolute;
  top: 50%;
  left: 16px;
  transform: translateY(-50%);
  color: $text-muted;
  pointer-events: none;
}

.search-input {
  width: 100%;
  height: 52px;
  padding: 0 52px 0 46px;
  border: 1px solid $border-strong;
  border-radius: $radius-lg;
  background: $bg-secondary;
  font-size: $font-size-lg;
  color: $text-primary;
  outline: none;
  transition:
    border-color $duration-fast,
    box-shadow $duration-fast,
    background-color $duration-fast;
  -webkit-appearance: none;
  appearance: none;

  &::placeholder {
    color: $text-muted;
  }

  &:hover {
    border-color: rgba(255, 255, 255, 0.22);
  }

  &:focus {
    border-color: rgba(255, 255, 255, 0.4);
    background: $bg-elevated;
    box-shadow: 0 0 0 4px rgba(255, 255, 255, 0.06);
  }

  &::-webkit-search-cancel-button {
    display: none;
  }
}

.search-clear {
  position: absolute;
  top: 50%;
  right: 8px;
  transform: translateY(-50%);
  display: grid;
  place-items: center;
  width: 36px;
  height: 36px;
  padding: 0;
  border: none;
  border-radius: $radius-md;
  background: transparent;
  color: $text-muted;
  cursor: pointer;
  transition:
    color $duration-fast,
    background-color $duration-fast;

  &:hover {
    color: $text-primary;
    background: $bg-hover;
  }
}

.search-hint {
  position: absolute;
  top: 50%;
  right: 14px;
  transform: translateY(-50%);
  display: grid;
  place-items: center;
  min-width: 22px;
  height: 22px;
  padding: 0 6px;
  border: 1px solid $border-strong;
  border-radius: 5px;
  font-family: inherit;
  font-size: $font-size-xs;
  color: $text-muted;
  pointer-events: none;

  .search-input:focus ~ & {
    opacity: 0;
  }

  @media (hover: none) {
    display: none;
  }
}

.results {
  @include container;
}

.results-head {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 16px;
  margin-bottom: 20px;
}

.results-title {
  font-size: $font-size-xl;
  font-weight: 600;
  letter-spacing: -0.015em;
}

.results-summary {
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  font-size: $font-size-sm;
  color: $text-muted;
  font-variant-numeric: tabular-nums;
}

.error {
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

.retry {
  @include button-secondary;
  margin-top: 16px;
}
</style>
