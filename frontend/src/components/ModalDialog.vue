<script setup lang="ts">
import { ref } from 'vue'
import CrossIcon from '@/assets/icons/CrossIcon.svg'

const { title, size } = defineProps<{
  title: string
  size?: 'default' | 'large' | 'tall'
}>()

const modal = ref<HTMLDialogElement>()

const showModal = () => {
  modal.value?.showModal()
}
const close = () => {
  modal.value?.close()
}

defineExpose({ showModal, close })
</script>

<template>
  <dialog
    class="dialog"
    :class="size && size !== 'default' ? size : undefined"
    ref="modal"
    closedby="any"
  >
    <header class="dialog-header">
      <p class="title-domain">{{ title }}</p>
      <button type="button" @click="close" aria-label="Close Modal Window" class="close-button">
        <CrossIcon />
      </button>
    </header>
    <div class="-body">
      <slot />
    </div>
  </dialog>
</template>

<style scoped>
.dialog {
  margin: auto;
  box-sizing: border-box;
  width: min(36rem, calc(100vw - 2rem));
  max-width: 1620px;
  padding: var(--spacing-xlg);
  border-radius: var(--radius-md);
  border: 1px solid var(--border-outline-variant);
  color: var(--text-on-surface);
  outline: none;
  background-color: var(--surface-container);
  &::backdrop {
    background-color: rgba(35, 35, 35, 0.4);
  }

  &.large {
    width: min(80vw, calc(100vw - 2rem));
    min-height: 32rem;
  }

  &.tall {
    min-height: 28rem;
  }
}

.dialog-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--spacing-xlg);
}

.title-domain {
  margin: 0;
  font-size: 1.25rem;
  line-height: 1.5rem;
  font-weight: 600;
}

:deep(label:not(:has(input[type='checkbox'], input[type='radio']))) {
  font-size: 0.875rem;
  font-weight: 600;
  color: var(--text-on-surface-variant-high);
}

.close-button {
  display: flex;
  padding: var(--spacing-xs);
  border: none;
  border-radius: var(--radius-sm);
  background: none;
  cursor: pointer;

  svg {
    color: var(--text-on-surface-variant-high);
    width: 1.5rem;
    height: 1.5rem;
  }
}

@media screen and (min-width: 1024px) {
  .dialog {
    overflow: auto;
  }
}
</style>
