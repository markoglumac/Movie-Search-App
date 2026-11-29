<script setup lang="ts">
import { RouterLink, useRouter } from 'vue-router'

const router = useRouter()

function goBack() {
  if (window.history.state?.back) router.back()
  else router.push('/')
}
</script>

<template>
  <main class="not-found">
    <p class="code">404</p>
    <h1 class="title">Page not found</h1>
    <p class="text">The page you’re looking for doesn’t exist or has been moved.</p>
    <div class="actions">
      <RouterLink to="/" class="btn-primary">Go to Discover</RouterLink>
      <button type="button" class="btn-secondary" @click="goBack">Go back</button>
    </div>
  </main>
</template>

<style scoped lang="scss">
.not-found {
  @include container;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 60vh;
  padding-top: 64px;
  padding-bottom: 64px;
  text-align: center;
}

.code {
  font-size: $font-size-md;
  font-weight: 500;
  color: $text-muted;
  font-variant-numeric: tabular-nums;
}

.title {
  margin-top: 8px;
  font-size: $font-size-3xl;
  font-weight: 600;
  line-height: 1.1;
  letter-spacing: -0.03em;
}

.text {
  max-width: 40ch;
  margin-top: 12px;
  color: $text-secondary;
}

.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 12px;
  margin-top: 32px;
}

.btn-primary {
  @include button-primary;
}

.btn-secondary {
  @include button-secondary;
}
</style>
