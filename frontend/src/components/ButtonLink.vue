<script setup lang="ts">
const {
  buttonStyle,
  disabled = undefined,
  component = 'button',
  size = 'default',
} = defineProps<{
  buttonStyle?: 'primary' | 'secondary' | 'tertiary' | 'error' | 'error-secondary'
  disabled?: boolean
  component?: 'button' | 'a' | 'RouterLink'
  size?: 'default' | 'thicker' | 'wide' | 'compact'
}>()
</script>

<template>
  <component
    :is="component"
    class="button"
    :class="[buttonStyle, { 'is-disabled': disabled }, size]"
    :disabled
  >
    <slot />
  </component>
</template>

<style scoped>
.button {
  --button-fg: var(--text-on-primary);
  --button-bg: var(--surface-primary);
  --button-border: var(--surface-primary);
  --button-hover-fg: var(--text-on-primary);
  --button-hover-bg: var(--surface-primary-hover);
  --button-hover-border: var(--surface-primary-hover);
  box-sizing: border-box;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--spacing-sm);
  width: fit-content;
  min-height: var(--control-height);
  padding: var(--spacing-sm) var(--spacing-md);
  border: 1px solid var(--button-border);
  border-radius: var(--radius-sm);
  background-color: var(--button-bg);
  color: var(--button-fg);
  font-family: inherit;
  font-size: 0.875rem;
  font-weight: 600;
  line-height: 1rem;
  text-decoration: none;
  white-space: nowrap;
  cursor: pointer;
  transition: var(--theme-transition);
}

.button:hover {
  border-color: var(--button-hover-border);
  background-color: var(--button-hover-bg);
  color: var(--button-hover-fg);
}

.wide {
  min-width: 250px;
  margin: auto;
}

.compact {
  min-height: 2.25rem;
  padding-inline: var(--spacing);
}

.thicker {
  min-height: 2.75rem;
  padding-inline: var(--spacing-xlg);
}

.secondary {
  --button-fg: var(--text-on-primary-variant);
  --button-bg: var(--surface-container);
  --button-border: var(--border-primary);
  --button-hover-fg: var(--text-on-primary-strong);
  --button-hover-bg: var(--surface-primary-container);
  --button-hover-border: var(--border-primary-strong);
}

.tertiary {
  --button-fg: var(--text-on-primary-variant);
  --button-bg: transparent;
  --button-border: transparent;
  --button-hover-fg: var(--text-on-primary-strong);
  --button-hover-bg: var(--surface-primary-container);
  --button-hover-border: transparent;
}

.error {
  --button-fg: var(--text-on-primary);
  --button-bg: var(--surface-error-container);
  --button-border: var(--surface-error-container);
  --button-hover-bg: var(--surface-error-container-hover);
  --button-hover-border: var(--surface-error-container-hover);
}

.error-secondary {
  --button-fg: var(--text-error);
  --button-bg: var(--surface-container);
  --button-border: var(--border-error);
  --button-hover-fg: var(--surface-error-container-hover);
  --button-hover-bg: var(--surface-error);
  --button-hover-border: var(--surface-error-container-hover);
}

.button.is-disabled,
.button[disabled],
.button[aria-disabled='true'] {
  --button-fg: var(--text-on-surface-variant);
  --button-bg: var(--surface-container-lowest);
  --button-border: var(--border-outline);
  cursor: not-allowed;
  pointer-events: none;
}

.tertiary.is-disabled,
.tertiary[disabled] {
  --button-bg: transparent;
  --button-border: transparent;
}
</style>
