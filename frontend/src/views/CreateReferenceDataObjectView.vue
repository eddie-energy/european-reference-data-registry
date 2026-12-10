<script lang="ts" setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { createReferenceDataObject } from '@/api'
import { updateReferenceDataObjects } from '@/stores/referenceDataObject'
import ButtonLink from '@/components/ButtonLink.vue'
import useToast from '@/composables/useToast'
import CrossIcon from '@/assets/icons/CrossIcon.svg'
import OptionalSelect from '@/components/OptionalSelect.vue'
import { referenceDataObjectCategoryLabels } from '@/constants/referenceDataObjectCategories'
import { functionalBuildingBlockLabels } from '@/constants/functionalBuildingBlocks'
import type { components } from '@/schema'

const router = useRouter()
const { success } = useToast()

const name = ref('')
const description = ref('')
const category = ref<components['schemas']['ReferenceDataObjectCategory']>()
const buildingBlock = ref<components['schemas']['FunctionalBuildingBlock']>()
const errorMessage = ref('')
const submitting = ref(false)

const submit = async () => {
  errorMessage.value = ''
  submitting.value = true

  const { data: referenceDataObject, error: referenceDataObjectError } =
    await createReferenceDataObject({
      name: name.value,
      description: description.value,
      category: category.value,
      buildingBlock: buildingBlock.value,
    })

  if (!referenceDataObject) {
    errorMessage.value =
      referenceDataObjectError?.message ?? 'Failed to create reference data object'
    submitting.value = false
    return
  }

  updateReferenceDataObjects()
  success(`"${referenceDataObject.name}" created`)
  router.push({
    name: 'reference-data-object',
    params: { id: referenceDataObject.id },
    query: { tab: 'edit' },
  })
}
</script>

<template>
  <main class="create-reference-data-object">
    <nav class="breadcrumb" aria-label="Breadcrumb">
      <RouterLink to="/">S3 Reference Data Registry</RouterLink>
      <span aria-hidden="true">/</span>
      <span aria-current="page">Create Reference Data Object</span>
    </nav>
    <h1 class="page-title">Create Reference Data Object</h1>
    <form class="create-form card" @submit.prevent="submit">
      <label>
        Name
        <input v-model="name" type="text" required />
      </label>
      <label>
        Description
        <textarea v-model="description" required></textarea>
      </label>
      <div class="category-field">
        <span>Category <span class="optional-hint">(optional)</span></span>
        <OptionalSelect
          label="Category"
          :options="referenceDataObjectCategoryLabels"
          v-model="category"
          :disabled="submitting"
        />
      </div>
      <div class="category-field">
        <span>Functional building block <span class="optional-hint">(optional)</span></span>
        <OptionalSelect
          label="Functional building block"
          :options="functionalBuildingBlockLabels"
          v-model="buildingBlock"
          :disabled="submitting"
        />
      </div>
      <p v-if="errorMessage" class="error-banner">
        <CrossIcon class="error-icon" />
        {{ errorMessage }}
      </p>
      <div class="actions">
        <ButtonLink component="RouterLink" to="/" buttonStyle="tertiary">Cancel</ButtonLink>
        <ButtonLink component="button" buttonStyle="primary" :disabled="submitting">
          {{ submitting ? 'Creating…' : 'Create' }}
        </ButtonLink>
      </div>
    </form>
  </main>
</template>

<style scoped>
.create-reference-data-object {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xlg);
}

.breadcrumb {
  display: flex;
  flex-wrap: wrap;
  gap: var(--spacing-sm);
  font-size: 0.875rem;
  color: var(--text-on-surface-variant);
}

.create-form {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-lg);
  max-width: 36rem;
  padding: var(--spacing-xlg);
}

label,
.category-field {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
  font-size: 0.875rem;
  font-weight: 600;
  color: var(--text-on-surface-variant-high);
}

.error-banner {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
  margin: 0;
  padding: var(--spacing) var(--spacing-md);
  border: 1px solid var(--border-error);
  border-radius: var(--radius-sm);
  background-color: var(--surface-error);
  color: var(--text-error);
  font-size: 0.875rem;
}

.error-icon {
  flex-shrink: 0;
  color: var(--text-error);
}

.actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: flex-end;
  gap: var(--spacing-sm);
}
</style>
