<script setup lang="ts" generic="T">
import { computed } from 'vue'
import { FlexRender } from '@tanstack/vue-table'
import type { Table } from '@tanstack/vue-table'
import PaginationBar from '@/components/PaginationBar.vue'
import { pageSizeOptions } from '@/constants/pagination'

const { table, emptyMessage, noMatchMessage } = defineProps<{
  table: Table<T>
  emptyMessage: string
  noMatchMessage: string
}>()

const ariaSortValues = { asc: 'ascending', desc: 'descending' } as const

const page = computed({
  get: () => table.getState().pagination.pageIndex + 1,
  set: (value) => table.setPageIndex(value - 1),
})

const pageSize = computed({
  get: () => table.getState().pagination.pageSize,
  set: (value) => table.setPageSize(value),
})

const textValue = (value: unknown) => (typeof value === 'string' ? value : undefined)

const ariaSort = (sorted: false | 'asc' | 'desc') => (sorted ? ariaSortValues[sorted] : 'none')
</script>

<template>
  <p v-if="!table.options.data.length" class="state">{{ emptyMessage }}</p>
  <p v-else-if="!table.getRowModel().rows.length" class="state">{{ noMatchMessage }}</p>
  <div v-else class="table-scroll">
    <table>
      <thead>
        <tr v-for="headerGroup in table.getHeaderGroups()" :key="headerGroup.id">
          <th
            v-for="header in headerGroup.headers"
            :key="header.id"
            :aria-sort="
              header.column.getCanSort() ? ariaSort(header.column.getIsSorted()) : undefined
            "
          >
            <button
              v-if="header.column.getCanSort()"
              type="button"
              class="sort-button"
              @click="header.column.getToggleSortingHandler()?.($event)"
            >
              <FlexRender
                v-if="!header.isPlaceholder"
                :render="header.column.columnDef.header"
                :props="header.getContext()"
              />
              <span v-if="header.column.getIsSorted() === 'asc'" aria-hidden="true">▲</span>
              <span v-else-if="header.column.getIsSorted() === 'desc'" aria-hidden="true">▼</span>
              <span v-else class="sort-hint" aria-hidden="true">⇅</span>
            </button>
            <FlexRender
              v-else-if="!header.isPlaceholder"
              :render="header.column.columnDef.header"
              :props="header.getContext()"
            />
          </th>
        </tr>
      </thead>
      <TransitionGroup tag="tbody" name="row">
        <tr v-for="row in table.getRowModel().rows" :key="row.id">
          <td
            v-for="cell in row.getVisibleCells()"
            :key="cell.id"
            :class="{ truncate: textValue(cell.getValue()) }"
            :title="textValue(cell.getValue())"
          >
            <FlexRender :render="cell.column.columnDef.cell" :props="cell.getContext()" />
          </td>
        </tr>
      </TransitionGroup>
    </table>
  </div>
  <PaginationBar
    v-if="table.getRowModel().rows.length"
    v-model:page="page"
    v-model:page-size="pageSize"
    :total="table.getPrePaginationRowModel().rows.length"
    :page-sizes="pageSizeOptions"
  />
</template>

<style scoped>
.state {
  margin: 0;
  padding: var(--spacing-lg) var(--spacing-xlg);
  color: var(--text-on-surface-variant);
}

.table-scroll {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
  text-align: left;
  font-size: 0.875rem;
}

th,
td {
  padding: var(--spacing) var(--spacing-md);
  border-bottom: 1px solid var(--border-outline-variant);
  vertical-align: middle;
}

td.truncate {
  max-width: var(--table-cell-max-width);
  overflow-wrap: anywhere;
}

th {
  border-bottom-color: var(--border-outline);
  font-weight: 600;
  color: var(--text-on-surface-variant-high);
  white-space: nowrap;
}

th:first-child,
td:first-child {
  padding-left: var(--spacing-xlg);
}

th:last-child,
td:last-child {
  padding-right: var(--spacing-xlg);
}

tbody tr:last-child td {
  border-bottom: none;
}

.row-move,
.row-enter-active,
.row-leave-active {
  transition:
    transform 0.25s ease,
    opacity 0.25s ease;
}

.row-enter-from,
.row-leave-to {
  opacity: 0;
}

.row-enter-from {
  transform: translateY(calc(-1 * var(--spacing-sm)));
}

@media (prefers-reduced-motion: reduce) {
  .row-move,
  .row-enter-active,
  .row-leave-active {
    transition: none;
  }
}

.sort-button {
  display: inline-flex;
  align-items: center;
  gap: var(--spacing-xs);
  padding: 0;
  border: none;
  background: none;
  color: inherit;
  font: inherit;
  font-weight: 600;
  cursor: pointer;
}

.sort-button:hover {
  color: var(--text-on-primary-strong);
}

.sort-hint {
  color: var(--text-on-surface-variant);
}

:deep(.chips) {
  display: flex;
  flex-wrap: wrap;
  gap: var(--spacing-xs);
  margin: 0;
  padding: 0;
  list-style: none;
}

:deep(.chips li) {
  display: inline-flex;
  align-items: center;
  height: 1.5rem;
  padding: 0 0.625rem;
  border: 1px solid var(--border-primary);
  border-radius: var(--radius-pill);
  background: var(--surface-primary-container);
  color: var(--text-on-primary-variant);
  font-size: 0.75rem;
  font-weight: 600;
}

:deep(.none) {
  color: var(--text-on-surface-variant);
}
</style>
