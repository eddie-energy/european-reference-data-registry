<script setup lang="ts">
import { onMounted, ref } from 'vue'
import OrganizationsPanel from '@/components/OrganizationsPanel.vue'
import { updateReferenceDataObjects } from '@/stores/referenceDataObject'
import { updateManagementOrganizations } from '@/stores/managementOrganizations'

const loading = ref(true)
const errorMessage = ref('')

onMounted(async () => {
  try {
    const results = await Promise.all([
      updateReferenceDataObjects(),
      updateManagementOrganizations(),
    ])
    errorMessage.value = results.find((result) => result.error)?.error?.message ?? ''
  } catch (error) {
    errorMessage.value = error instanceof Error ? error.message : 'Failed to load responsibilities'
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <main class="management">
    <header class="page-header">
      <h1 class="page-title">Responsibilities</h1>
      <p class="page-subtitle">Assign organizations to reference data objects and nations.</p>
    </header>
    <p v-if="loading" class="state">Loading…</p>
    <OrganizationsPanel v-else />
    <p v-if="errorMessage" role="alert" class="error">{{ errorMessage }}</p>
  </main>
</template>

<style scoped>
.management {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xlg);
}

.page-header {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}

p {
  margin: 0;
}

.state {
  color: var(--text-on-surface-variant);
}

.error {
  color: var(--text-error);
}
</style>
