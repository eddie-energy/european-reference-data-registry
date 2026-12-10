<script setup lang="ts">
import InfoCircleIcon from '@/assets/icons/InfoCircleIcon.svg'
</script>

<template>
  <div class="banner" role="note">
    <div class="banner-inner">
      <InfoCircleIcon aria-hidden="true" />
      <p><strong>In active development.</strong> Design and features may change at any time.</p>
    </div>
  </div>
</template>

<style scoped>
.banner {
  position: sticky;
  top: var(--header-height);
  background-color: var(--surface-info);
  border-bottom: 1px solid var(--border-info);
  color: var(--text-info);
}

.banner-inner {
  box-sizing: border-box;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--spacing-sm);
  max-width: var(--content-max-width);
  margin: 0 auto;
  padding: var(--spacing-sm) var(--spacing-xxl);
  font-size: 0.875rem;
}

.banner-inner svg {
  flex: none;
  width: 1.125rem;
  height: 1.125rem;
}

p {
  margin: 0;
}

@media (max-width: 40rem) {
  .banner-inner {
    padding-inline: var(--spacing-md);
  }
}
</style>
