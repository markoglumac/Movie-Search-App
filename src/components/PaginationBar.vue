<script setup lang="ts">
import { computed } from 'vue'
import AppIcon from './AppIcon.vue'

const props = defineProps<{
  currentPage: number
  totalPages: number
}>()

const emit = defineEmits<{
  (e: 'page-change', page: number): void
}>()

// TMDB never serves past page 500
const lastPage = computed(() => Math.min(props.totalPages, 500))

const pages = computed<(number | '...')[]>(() => {
  const total = lastPage.value
  const current = props.currentPage

  if (total <= 7) {
    return Array.from({ length: total }, (_, i) => i + 1)
  }

  const result: (number | '...')[] = [1]
  if (current > 3) result.push('...')

  const start = Math.max(2, current - 1)
  const end = Math.min(total - 1, current + 1)
  for (let i = start; i <= end; i++) result.push(i)

  if (current < total - 2) result.push('...')
  result.push(total)
  return result
})
</script>

<template>
  <nav v-if="lastPage > 1" class="pagination" aria-label="Pagination">
    <button
      type="button"
      class="step"
      :disabled="currentPage === 1"
      @click="emit('page-change', currentPage - 1)"
    >
      <AppIcon name="chevron-left" />
      <span>Previous</span>
    </button>

    <ol class="pages">
      <li v-for="(page, i) in pages" :key="`${page}-${i}`">
        <span v-if="page === '...'" class="ellipsis" aria-hidden="true">…</span>
        <button
          v-else
          type="button"
          class="page"
          :class="{ active: page === currentPage }"
          :aria-current="page === currentPage ? 'page' : undefined"
          :aria-label="`Page ${page}`"
          @click="emit('page-change', page)"
        >
          {{ page }}
        </button>
      </li>
    </ol>

    <button
      type="button"
      class="step"
      :disabled="currentPage === lastPage"
      @click="emit('page-change', currentPage + 1)"
    >
      <span>Next</span>
      <AppIcon name="chevron-right" />
    </button>
  </nav>
</template>

<style scoped lang="scss">
.pagination {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin-top: 64px;
  padding-top: 24px;
  border-top: 1px solid $border;
}

.step {
  @include button-ghost;
  padding: 0 12px;

  @include screenSize480 {
    width: 40px;
    padding: 0;

    span {
      @include visually-hidden;
    }
  }
}

.pages {
  display: flex;
  align-items: center;
  gap: 2px;
  margin: 0;
  padding: 0;
  list-style: none;
}

.page {
  @include button-ghost;
  min-width: 40px;
  padding: 0 8px;
  font-variant-numeric: tabular-nums;

  @include screenSize480 {
    min-width: 34px;
    padding: 0 4px;
  }

  &.active {
    background: $bg-elevated;
    color: $text-primary;
    box-shadow: inset 0 0 0 1px $border-strong;
  }
}

.ellipsis {
  display: inline-block;
  width: 28px;
  text-align: center;
  color: $text-muted;

  @include screenSize480 {
    width: 18px;
  }
}
</style>
