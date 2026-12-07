<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useRouter } from 'vue-router'
import {
  referenceDataObject,
  updateReferenceDataObject,
  updateReferenceDataObjects,
} from '@/stores/referenceDataObject'
import {
  createVersion,
  publishVersion,
  deleteReferenceDataObject,
  deleteVersion,
  unlinkField,
  reorderFields,
  updateReferenceDataObjectCategory,
  updateReferenceDataObjectBuildingBlock,
  updateVersionS2Link,
} from '@/api'
import FieldForm from '@/components/FieldForm.vue'
import ButtonLink from '@/components/ButtonLink.vue'
import ChevronUpIcon from '@/assets/icons/ChevronUpIcon.svg'
import ChevronDownSmallIcon from '@/assets/icons/ChevronDownSmallIcon.svg'
import InfoCircleIcon from '@/assets/icons/InfoCircleIcon.svg'
import TrashIcon from '@/assets/icons/TrashIcon.svg'
import { useConfirmDialog } from '@/composables/confirm-dialog'
import useToast from '@/composables/useToast'
import { userRole } from '@/stores/userInfo'
import type { components } from '@/schema'
import OptionalSelect from '@/components/OptionalSelect.vue'
import { referenceDataObjectCategoryLabels } from '@/constants/referenceDataObjectCategories'
import { functionalBuildingBlockLabels } from '@/constants/functionalBuildingBlocks'

const { id } = defineProps<{ id: components['parameters']['ReferenceDataObjectId'] }>()

const router = useRouter()
const { confirm } = useConfirmDialog()
const { danger, success } = useToast()

const load = () => updateReferenceDataObject(id)

const draftVersion = computed(() => {
  const versions = referenceDataObject.value?.versions
  const lastVersion = versions?.[versions.length - 1]
  return lastVersion?.publishState === 'DRAFT' ? lastVersion : undefined
})

const previousVersion = computed(() => {
  const versions = referenceDataObject.value?.versions ?? []
  const withoutDraft = draftVersion.value
    ? versions.filter((version) => version.id !== draftVersion.value!.id)
    : versions
  return withoutDraft[withoutDraft.length - 1]
})

const draftHasChanges = computed(() => {
  if (!draftVersion.value) return false
  if (!previousVersion.value) return true
  const draftFieldIds = draftVersion.value.fields.map((field) => field.id)
  const previousFieldIds = previousVersion.value.fields.map((field) => field.id)
  return (
    (draftVersion.value.s2Link ?? null) !== (previousVersion.value.s2Link ?? null) ||
    draftFieldIds.length !== previousFieldIds.length ||
    draftFieldIds.some((fieldId, index) => fieldId !== previousFieldIds[index])
  )
})

const hasFields = computed(() =>
  (referenceDataObject.value?.versions ?? []).some((version) => version.fields.length > 0),
)

const isDraftMode = computed(() =>
  (referenceDataObject.value?.versions ?? []).every((version) => version.publishState === 'DRAFT'),
)

const isOperationalEntity = computed(() => userRole.value === 'operationalEntity')

const canDeleteObject = computed(
  () => isOperationalEntity.value && (!hasFields.value || isDraftMode.value),
)

const canDeleteDraftVersion = computed(
  () =>
    isOperationalEntity.value &&
    !!draftVersion.value &&
    (referenceDataObject.value?.versions.length ?? 0) > 1,
)

const submitting = ref(false)

const setCategory = async (
  category: components['schemas']['ReferenceDataObjectCategory'] | undefined,
) => {
  submitting.value = true
  try {
    const { data, error } = await updateReferenceDataObjectCategory(id, { category })
    if (!data) {
      danger(error?.message ?? 'Failed to update category')
      return
    }
    referenceDataObject.value = data
    await updateReferenceDataObjects()
    success('Category updated')
  } finally {
    submitting.value = false
  }
}

const setBuildingBlock = async (
  buildingBlock: components['schemas']['FunctionalBuildingBlock'] | undefined,
) => {
  submitting.value = true
  try {
    const { data, error } = await updateReferenceDataObjectBuildingBlock(id, { buildingBlock })
    if (!data) {
      danger(error?.message ?? 'Failed to update building block')
      return
    }
    referenceDataObject.value = data
    await updateReferenceDataObjects()
    success('Building block updated')
  } catch {
    danger('Failed to update building block')
  } finally {
    submitting.value = false
  }
}

const s2LinkDraft = ref('')
watch(
  () => draftVersion.value?.s2Link,
  (link) => {
    s2LinkDraft.value = link ?? ''
  },
  { immediate: true },
)

const s2LinkUnchanged = computed(
  () => s2LinkDraft.value.trim() === (draftVersion.value?.s2Link ?? ''),
)

const saveS2Link = async () => {
  if (!draftVersion.value) return
  const s2Link = s2LinkDraft.value.trim() || null
  submitting.value = true
  try {
    const { data, error } = await updateVersionS2Link(id, draftVersion.value.id, { s2Link })
    if (!data) {
      danger(error?.message ?? 'Failed to update S2 link — use an http(s) URL')
      return
    }
    success(s2Link ? 'S2 link updated' : 'S2 link removed')
    await load()
  } catch {
    danger('Failed to update S2 link')
  } finally {
    submitting.value = false
  }
}

const startNewVersion = async () => {
  submitting.value = true
  try {
    const { error } = await createVersion(id)
    if (error) {
      danger(error.message ?? 'Failed to start new version')
      return
    }
    await load()
  } finally {
    submitting.value = false
  }
}

const publish = async () => {
  if (!draftVersion.value || !draftHasChanges.value) return
  if (
    !(await confirm(
      'Publish version',
      `Publish version ${draftVersion.value.versionCode}? It will become visible to all users and can't be unpublished.`,
    ))
  )
    return
  submitting.value = true
  try {
    const { error } = await publishVersion(id, draftVersion.value.id)
    if (error) {
      danger(error.message ?? 'Failed to publish version')
      return
    }
    success(`Version ${draftVersion.value.versionCode} published`)
    await load()
  } finally {
    submitting.value = false
  }
}

const deleteDraftVersion = async () => {
  if (!draftVersion.value) return
  if (
    !(await confirm(
      'Delete draft version',
      `Delete draft version ${draftVersion.value.versionCode}? Fields only used in this draft will be removed. This cannot be undone.`,
    ))
  )
    return
  submitting.value = true
  try {
    const { error } = await deleteVersion(id, draftVersion.value.id)
    if (error) {
      danger(error.message ?? 'Failed to delete draft version')
      return
    }
    success(`Draft version ${draftVersion.value.versionCode} deleted`)
    await load()
  } finally {
    submitting.value = false
  }
}

const deleteField = async (fieldId: string, fieldName: string) => {
  if (!draftVersion.value) return
  if (!(await confirm('Delete field', `Delete "${fieldName}"? This cannot be undone.`))) return
  submitting.value = true
  try {
    const { error } = await unlinkField(id, draftVersion.value.id, fieldId)
    if (error) {
      danger(error.message ?? 'Failed to delete field')
      return
    }
    success(`Field "${fieldName}" deleted`)
    await load()
  } finally {
    submitting.value = false
  }
}

const moveField = async (fieldId: string, direction: 'up' | 'down') => {
  if (!draftVersion.value) return
  const fields = draftVersion.value.fields
  const index = fields.findIndex((field) => field.id === fieldId)
  const swapWith = direction === 'up' ? index - 1 : index + 1
  if (index === -1 || swapWith < 0 || swapWith >= fields.length) return

  const current = fields[index]
  const neighbor = fields[swapWith]
  if (!current || !neighbor) return

  const reordered = fields.map((field, position) => {
    if (position === index) return neighbor
    if (position === swapWith) return current
    return field
  })
  const fieldIds = reordered.map((field) => field.id)

  submitting.value = true
  try {
    const { error } = await reorderFields(id, draftVersion.value.id, fieldIds)
    if (error) {
      danger(error.message ?? 'Failed to reorder fields')
      return
    }
    await load()
  } finally {
    submitting.value = false
  }
}

const deleteObject = async () => {
  if (!canDeleteObject.value) return
  const objectName = referenceDataObject.value?.name
  const message = hasFields.value
    ? 'Delete this reference data object? All of its fields will also be deleted. This cannot be undone.'
    : 'Delete this reference data object? This cannot be undone.'
  if (!(await confirm('Delete reference data object', message))) return

  for (const version of referenceDataObject.value?.versions ?? []) {
    for (const field of version.fields) {
      const { error } = await unlinkField(id, version.id, field.id)
      if (error) {
        danger(error.message ?? 'Failed to delete field')
        return
      }
    }
  }

  const { error } = await deleteReferenceDataObject(id)
  if (error) {
    danger(error.message ?? 'Failed to delete — remove all fields first')
    return
  }
  success(`"${objectName}" deleted`)
  await updateReferenceDataObjects()
  router.push({ name: 'dashboard' })
}

const optionNames = (field: components['schemas']['FieldDto']) =>
  field.options.map((option) => option.name).join(', ')

const sampleValue = (field: components['schemas']['FieldDto']): string => {
  switch (field.dataType) {
    case 'NUMBER':
      return '123'
    case 'DATE':
      return new Date().toISOString().slice(0, 10)
    case 'ENUM':
      return field.options[0]?.name ?? '—'
    default:
      return 'Sample text'
  }
}
</script>

<template>
  <div class="editor">
    <section v-if="isOperationalEntity" class="card editor-card" aria-labelledby="settings-heading">
      <div class="card-header">
        <h2 id="settings-heading" class="section-title">Object settings</h2>
        <ButtonLink
          v-if="canDeleteObject"
          component="button"
          buttonStyle="error-secondary"
          @click="deleteObject"
        >
          <TrashIcon aria-hidden="true" />Delete reference data object
        </ButtonLink>
      </div>
      <div class="settings-grid">
        <div class="setting">
          <span class="field-label">Category <span class="optional-hint">(optional)</span></span>
          <OptionalSelect
            label="Category"
            :options="referenceDataObjectCategoryLabels"
            :model-value="referenceDataObject?.category"
            :disabled="submitting"
            @update:model-value="setCategory"
          />
        </div>
        <div class="setting">
          <span class="field-label">
            Functional building block <span class="optional-hint">(optional)</span>
          </span>
          <OptionalSelect
            label="Functional building block"
            :options="functionalBuildingBlockLabels"
            :model-value="referenceDataObject?.buildingBlock"
            :disabled="submitting"
            @update:model-value="setBuildingBlock"
          />
        </div>
      </div>
    </section>

    <template v-if="draftVersion">
      <section class="card fields-card" aria-labelledby="fields-heading">
        <div class="card-header">
          <div class="heading-row">
            <h2 id="fields-heading" class="section-title">Fields</h2>
            <span class="tag tag-info">Draft · Version {{ draftVersion.versionCode }}</span>
          </div>
        </div>
        <p v-if="!draftVersion.fields.length" class="empty">No fields yet — add one below.</p>
        <ol v-else class="field-list">
          <li class="field-row built-in">
            <span v-if="isOperationalEntity" class="move-buttons"></span>
            <span class="field-name">Country</span>
            <span class="field-preview" title="Preview only — not saved data">Preview: AUT</span>
            <span v-if="isOperationalEntity" class="field-actions"></span>
          </li>
          <li v-for="(field, index) in draftVersion.fields" :key="field.id" class="field-row">
            <span v-if="isOperationalEntity" class="move-buttons">
              <ButtonLink
                component="button"
                buttonStyle="secondary"
                size="compact"
                class="icon-button"
                :disabled="index === 0 || submitting"
                :aria-label="`Move ${field.name} up`"
                @click="moveField(field.id, 'up')"
              >
                <ChevronUpIcon aria-hidden="true" />
              </ButtonLink>
              <ButtonLink
                component="button"
                buttonStyle="secondary"
                size="compact"
                class="icon-button"
                :disabled="index === draftVersion.fields.length - 1 || submitting"
                :aria-label="`Move ${field.name} down`"
                @click="moveField(field.id, 'down')"
              >
                <ChevronDownSmallIcon aria-hidden="true" />
              </ButtonLink>
            </span>
            <span class="field-name">
              {{ field.name }}
              <span v-if="field.mandatory" class="mandatory" title="Mandatory field">*</span>
            </span>
            <span class="tag" :title="field.dataType === 'ENUM' ? optionNames(field) : undefined">
              {{ field.dataType.toLowerCase() }}
            </span>
            <span class="field-preview" title="Preview only — not saved data">
              Preview: {{ sampleValue(field) }}
            </span>
            <span v-if="isOperationalEntity" class="field-actions">
              <ButtonLink
                component="button"
                buttonStyle="error-secondary"
                size="compact"
                :disabled="submitting"
                @click="deleteField(field.id, field.name)"
              >
                Delete
              </ButtonLink>
            </span>
          </li>
        </ol>
        <div class="add-field">
          <FieldForm :id :version-id="draftVersion.id" @created="load" />
        </div>
      </section>

      <form
        v-if="isOperationalEntity"
        class="card editor-card s2-link-form"
        @submit.prevent="saveS2Link"
      >
        <label>
          <span class="field-label">
            S2 message model link <span class="optional-hint">(optional)</span>
          </span>
          <input
            v-model="s2LinkDraft"
            type="url"
            placeholder="https://"
            pattern="https?://\S+"
            maxlength="2048"
            :disabled="submitting"
          />
        </label>
        <ButtonLink
          component="button"
          type="submit"
          buttonStyle="secondary"
          :disabled="submitting || s2LinkUnchanged"
        >
          Save S2 link
        </ButtonLink>
      </form>

      <div v-if="isOperationalEntity && !draftHasChanges" class="alert" role="status">
        <InfoCircleIcon aria-hidden="true" />
        <p>
          <strong>No changes from version {{ previousVersion?.versionCode }}</strong
          ><br />
          Add, remove or reorder a field, or change the S2 link, to publish.
        </p>
      </div>

      <div class="draft-actions">
        <ButtonLink
          v-if="canDeleteDraftVersion"
          component="button"
          buttonStyle="error-secondary"
          :disabled="submitting"
          @click="deleteDraftVersion"
        >
          <TrashIcon aria-hidden="true" />Delete draft version {{ draftVersion.versionCode }}
        </ButtonLink>
        <ButtonLink
          v-if="isOperationalEntity"
          component="button"
          class="publish-button"
          :disabled="submitting || !draftHasChanges"
          @click="publish"
        >
          Publish version {{ draftVersion.versionCode }}
        </ButtonLink>
      </div>
    </template>

    <div v-else-if="isOperationalEntity">
      <ButtonLink component="button" :disabled="submitting" @click="startNewVersion">
        Start new version
      </ButtonLink>
    </div>
    <div v-else class="alert" role="status">
      <InfoCircleIcon aria-hidden="true" />
      <p>An Operational Entity must start a draft before national fields can be added.</p>
    </div>
  </div>
</template>

<style scoped>
.editor {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xlg);
}

.editor-card {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
  padding: var(--spacing-xlg);
}

.card-header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: var(--spacing-md);
}

.fields-card {
  overflow: hidden;
}

.fields-card .card-header {
  padding: var(--spacing-lg) var(--spacing-xlg);
  border-bottom: 1px solid var(--border-outline-variant);
}

.heading-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--spacing);
}

.settings-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(16rem, 1fr));
  gap: var(--spacing-md);
}

.setting,
.s2-link-form label {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}

.field-label {
  font-size: 0.875rem;
  font-weight: 600;
  color: var(--text-on-surface-variant-high);
}

.empty {
  margin: 0;
  padding: var(--spacing-lg) var(--spacing-xlg);
  color: var(--text-on-surface-variant);
}

.field-list {
  margin: 0;
  padding: 0;
  list-style: none;
}

.field-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--spacing-md);
  padding: var(--spacing) var(--spacing-xlg);
  border-bottom: 1px solid var(--border-outline-variant);
  font-size: 0.875rem;
}

.field-row.built-in {
  background-color: var(--surface);
}

.move-buttons {
  display: flex;
  gap: var(--spacing-xs);
  width: 4.75rem;
}

.icon-button {
  width: 2.25rem;
  padding: 0;
}

.field-name {
  display: flex;
  flex: 1 1 10rem;
  align-items: center;
  gap: 2px;
  font-weight: 600;
}

.mandatory {
  color: var(--text-error);
}

.field-preview {
  width: 12rem;
  font-style: italic;
  color: var(--text-on-surface-variant);
}

.field-actions {
  display: flex;
  justify-content: flex-end;
  width: 6rem;
}

.add-field {
  padding: var(--spacing-md) var(--spacing-xlg);
  background-color: var(--surface-primary-container);
}

.s2-link-form {
  flex-direction: row;
  flex-wrap: wrap;
  align-items: flex-end;
}

.s2-link-form label {
  flex: 1 1 24rem;
}

.draft-actions {
  display: flex;
  flex-wrap: wrap;
  gap: var(--spacing);
}

.publish-button {
  margin-left: auto;
}
</style>
