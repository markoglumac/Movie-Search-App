<script setup lang="ts">
import { RouterView, RouterLink } from 'vue-router'
import { useFavoritesStore } from '@/stores/favorites'

const favoritesStore = useFavoritesStore()
</script>

<template>
  <a href="#main" class="skip-link">Skip to content</a>
  <header class="topbar">
    <div class="topbar-inner">
      <RouterLink to="/" class="brand" aria-label="Movie Search home">
        <span class="brand-mark" aria-hidden="true"></span>
        Movie Search
      </RouterLink>
      <nav class="nav" aria-label="Primary">
        <RouterLink to="/" class="nav-link">Discover</RouterLink>
        <RouterLink to="/favorites" class="nav-link">
          Favorites
          <span v-if="favoritesStore.count" class="count">{{ favoritesStore.count }}</span>
        </RouterLink>
      </nav>
    </div>
  </header>

  <RouterView id="main" />

  <footer class="footer">
    <div class="footer-inner">
      <div class="attribution">
        <a
          href="https://www.themoviedb.org"
          target="_blank"
          rel="noopener"
          class="tmdb-link"
          aria-label="The Movie Database (TMDB), opens in a new tab"
        >
          <img src="/tmdb-logo.svg" alt="" width="92" height="12" class="tmdb-logo" />
        </a>
        <p>
          This website uses TMDB and the TMDB APIs but is not endorsed, certified, or otherwise
          approved by TMDB.
        </p>
      </div>
      <p class="credit">Built by Marko Glumac</p>
    </div>
  </footer>
</template>

<style scoped lang="scss">
.skip-link {
  position: absolute;
  top: 8px;
  left: 8px;
  z-index: 100;
  padding: 8px 12px;
  border-radius: $radius-sm;
  background: $text-primary;
  color: $bg-primary;
  font-size: $font-size-sm;
  font-weight: 500;
  text-decoration: none;
  transform: translateY(-200%);

  &:focus-visible {
    transform: none;
  }
}

.topbar {
  position: sticky;
  top: 0;
  z-index: 20;
  background: rgba($bg-primary, 0.8);
  backdrop-filter: saturate(1.4) blur(12px);
  -webkit-backdrop-filter: saturate(1.4) blur(12px);
  border-bottom: 1px solid $border;
}

.topbar-inner {
  @include container;
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 60px;
}

.brand {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-size: 15px;
  font-weight: 600;
  letter-spacing: -0.01em;
  text-decoration: none;
  color: $text-primary;
  border-radius: $radius-sm;
}

// A tiny "frame" glyph: two stacked bars, reads as a film frame without being literal
.brand-mark {
  width: 18px;
  height: 18px;
  border-radius: 4px;
  background: linear-gradient(
    to bottom,
    $text-primary 0 30%,
    transparent 30% 40%,
    $text-primary 40% 100%
  );
}

.nav {
  display: flex;
  gap: 4px;
}

.nav-link {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  height: 36px;
  padding: 0 12px;
  border-radius: $radius-md;
  font-size: $font-size-md;
  font-weight: 500;
  color: $text-secondary;
  text-decoration: none;
  transition:
    color $duration-fast,
    background-color $duration-fast;

  &:hover {
    color: $text-primary;
  }

  &.router-link-exact-active {
    color: $text-primary;
    background: $bg-elevated;
  }
}

.count {
  min-width: 20px;
  height: 20px;
  padding: 0 6px;
  border-radius: $radius-full;
  background: $bg-hover;
  color: $text-primary;
  font-size: $font-size-xs;
  font-weight: 600;
  line-height: 20px;
  text-align: center;
  font-variant-numeric: tabular-nums;
}

.footer {
  margin-top: 96px;
  border-top: 1px solid $border;
}

.footer-inner {
  @include container;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 24px;
  padding-top: 24px;
  padding-bottom: 32px;
  font-size: $font-size-sm;
  color: $text-muted;

  @include screenSize768 {
    flex-direction: column;
    gap: 16px;
  }
}

.attribution {
  display: flex;
  flex-direction: column;
  gap: 10px;
  max-width: 60ch;
}

.tmdb-link {
  align-self: flex-start;
  border-radius: 2px;
  opacity: 0.85;
  transition: opacity $duration-fast;

  &:hover {
    opacity: 1;
  }
}

// TMDB's brand mark is used unmodified, per their logo guidelines
.tmdb-logo {
  height: 12px;
  width: auto;
}

.credit {
  flex-shrink: 0;
}
</style>
