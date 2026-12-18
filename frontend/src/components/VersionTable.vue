<script setup lang="ts">
defineProps<{
  versionCode: number
  publishState: 'DRAFT' | 'PUBLISHED'
  colspan: number
  animateRows?: boolean
}>()
</script>

<template>
  <div class="table-scroll">
    <table>
      <thead>
        <tr class="version-row">
          <th :colspan>
            <span class="version-label">
              Version {{ versionCode }}
              <span class="tag" :class="publishState === 'PUBLISHED' ? 'tag-success' : 'tag-info'">
                {{ publishState === 'PUBLISHED' ? 'Published' : 'Draft' }}
              </span>
            </span>
          </th>
        </tr>
        <slot name="header" />
      </thead>
      <TransitionGroup v-if="animateRows" tag="tbody" name="row">
        <slot />
      </TransitionGroup>
      <tbody v-else>
        <slot />
      </tbody>
    </table>
  </div>
</template>

<style scoped>
.table-scroll {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.875rem;
}

:deep(th),
:deep(td) {
  text-align: left;
  padding: var(--spacing) var(--spacing-md);
  border-bottom: 1px solid var(--border-outline-variant);
  white-space: nowrap;
}

:deep(td.truncate) {
  max-width: var(--table-cell-max-width);
  overflow-wrap: anywhere;
  white-space: normal;
}

:deep(th) {
  font-weight: 600;
  color: var(--text-on-surface-variant-high);
  border-bottom-color: var(--border-outline);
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

.version-row th {
  background-color: var(--surface-container-highest);
  color: var(--text-on-primary-strong);
}

.version-label {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
}
</style>
