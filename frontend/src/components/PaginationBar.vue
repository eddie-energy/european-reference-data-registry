<script setup lang="ts">
import { computed, useId } from 'vue'

const { total, pageSizes } = defineProps<{
  total: number
  pageSizes?: number[]
}>()

const page = defineModel<number>('page', { required: true })
const pageSize = defineModel<number>('pageSize', { required: true })

const selectId = useId()

const pageCount = computed(() => Math.max(1, Math.ceil(total / pageSize.value)))
const firstItem = computed(() => (total ? (page.value - 1) * pageSize.value + 1 : 0))
const lastItem = computed(() => Math.min(page.value * pageSize.value, total))

const goTo = (target: number) => {
  page.value = Math.min(Math.max(target, 1), pageCount.value)
}

const changePageSize = (event: Event) => {
  pageSize.value = Number((event.target as HTMLSelectElement).value)
  page.value = 1
}
</script>

<template>
  <nav v-if="total" class="pagination" aria-label="Pagination">
    <div v-if="pageSizes" class="page-size">
      <label :for="selectId">Rows per page</label>
      <select :id="selectId" :value="pageSize" @change="changePageSize">
        <option v-for="size in pageSizes" :key="size" :value="size">{{ size }}</option>
      </select>
    </div>
    <span class="range" aria-live="polite">{{ firstItem }}–{{ lastItem }} of {{ total }}</span>
    <div class="controls">
      <button type="button" :disabled="page <= 1" aria-label="First page" @click="goTo(1)">
        «
      </button>
      <button
        type="button"
        :disabled="page <= 1"
        aria-label="Previous page"
        @click="goTo(page - 1)"
      >
        ‹
      </button>
      <span class="current">Page {{ page }} of {{ pageCount }}</span>
      <button
        type="button"
        :disabled="page >= pageCount"
        aria-label="Next page"
        @click="goTo(page + 1)"
      >
        ›
      </button>
      <button
        type="button"
        :disabled="page >= pageCount"
        aria-label="Last page"
        @click="goTo(pageCount)"
      >
        »
      </button>
    </div>
  </nav>
</template>

<style scoped>
.pagination {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: flex-end;
  gap: var(--spacing-md) var(--spacing-lg);
  padding: var(--spacing-md) var(--spacing-xlg);
  border-top: 1px solid var(--border-outline-variant);
  color: var(--text-on-surface-variant-high);
  font-size: 0.875rem;
}

.page-size {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
}

.page-size select {
  width: auto;
}

.controls {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
}

.controls button {
  box-sizing: border-box;
  min-width: 2rem;
  height: 2rem;
  padding: 0 var(--spacing-sm);
  border: 1px solid var(--border-outline);
  border-radius: var(--radius-sm);
  background: var(--surface-container);
  color: var(--text-on-surface-variant-high);
  font: inherit;
  font-weight: 600;
  cursor: pointer;
  transition: var(--theme-transition);
}

.controls button:hover:not(:disabled) {
  border-color: var(--border-primary);
  background: var(--surface-primary-container);
  color: var(--text-on-primary-strong);
}

.controls button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.current {
  white-space: nowrap;
}
</style>
