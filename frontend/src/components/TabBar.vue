<script setup lang="ts">
const { tabs } = defineProps<{ tabs: { id: string; label: string }[] }>()
const active = defineModel<string>({ required: true })

const move = (offset: number, event: KeyboardEvent) => {
  const index = tabs.findIndex((tab) => tab.id === active.value)
  const next = tabs[(index + offset + tabs.length) % tabs.length]
  if (!next) return
  active.value = next.id
  const bar = (event.currentTarget as HTMLElement).parentElement
  bar?.querySelector<HTMLElement>(`#tab-${next.id}`)?.focus()
}
</script>

<template>
  <div class="tab-bar" role="tablist">
    <button
      v-for="tab in tabs"
      :id="`tab-${tab.id}`"
      :key="tab.id"
      type="button"
      role="tab"
      :aria-selected="active === tab.id"
      :aria-controls="`panel-${tab.id}`"
      :tabindex="active === tab.id ? 0 : -1"
      :class="{ active: active === tab.id }"
      @click="active = tab.id"
      @keydown.right.prevent="move(1, $event)"
      @keydown.left.prevent="move(-1, $event)"
    >
      {{ tab.label }}
    </button>
  </div>
</template>

<style scoped>
.tab-bar {
  display: flex;
  flex-wrap: wrap;
  gap: var(--spacing-lg);
  border-bottom: 1px solid var(--border-outline-variant);
}

button {
  margin-bottom: -1px;
  padding: var(--spacing) var(--spacing-xs);
  border: none;
  border-bottom: 3px solid transparent;
  background: none;
  color: var(--text-on-surface-variant);
  font: inherit;
  font-size: 1rem;
  cursor: pointer;
  transition: var(--theme-transition);
}

button:hover {
  color: var(--text-on-primary-strong);
}

button.active {
  border-bottom-color: var(--text-on-primary-variant);
  color: var(--text-on-primary-strong);
  font-weight: 600;
}
</style>
