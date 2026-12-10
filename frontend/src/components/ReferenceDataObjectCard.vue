<script lang="ts" setup>
import type { components } from '@/schema'
import { computed } from 'vue'
import ButtonLink from './ButtonLink.vue'
import ArrowRightIcon from '@/assets/icons/ArrowRightIcon.svg'
import NetworkIcon from '@/assets/icons/NetworkIcon.svg'
import { userRole } from '@/stores/userInfo'
import { deleteReferenceDataObject, unlinkField } from '@/api'
import { updateReferenceDataObjects } from '@/stores/referenceDataObject'
import { useConfirmDialog } from '@/composables/confirm-dialog'
import useToast from '@/composables/useToast'

const { name, description, category, id, versions } =
  defineProps<components['schemas']['ReferenceDataObjectDetail']>()

const { confirm } = useConfirmDialog()
const { danger, success } = useToast()

const hasFields = computed(() => versions.some((version) => version.fields.length > 0))

const isDraftMode = computed(() => versions.every((version) => version.publishState === 'DRAFT'))

const canDeleteObject = computed(() => !hasFields.value || isDraftMode.value)

const deleteObject = async () => {
  if (!canDeleteObject.value) return
  const message = hasFields.value
    ? `Delete "${name}"? All of its fields will also be deleted. This cannot be undone.`
    : `Delete "${name}"? This cannot be undone.`
  if (!(await confirm('Delete reference data object', message))) return

  for (const version of versions) {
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
  success(`"${name}" deleted`)
  await updateReferenceDataObjects()
}

const visibleVersions = computed(() =>
  userRole.value === 'operationalEntity'
    ? versions
    : versions.filter((version) => version.publishState === 'PUBLISHED'),
)
const latestVersion = computed(() => visibleVersions.value[visibleVersions.value.length - 1])
const latestPublishedVersion = computed(() =>
  [...visibleVersions.value].reverse().find((version) => version.publishState === 'PUBLISHED'),
)
const hasChanges = computed(
  () => latestVersion.value?.publishState === 'DRAFT' && !!latestPublishedVersion.value,
)
</script>

<template>
  <article class="reference-data-object-card card">
    <div class="card-head">
      <div class="icon-tile" aria-hidden="true"><NetworkIcon /></div>
      <div class="title-block">
        <h3 class="name">{{ name }}</h3>
        <span v-if="category" class="tag tag-secondary">{{
          category === 'ROLE' ? 'Role' : 'Service'
        }}</span>
      </div>
    </div>
    <p class="description">{{ description }}</p>
    <p v-if="userRole === 'operationalEntity' && latestVersion" class="version-info">
      <template v-if="hasChanges">
        Version {{ latestPublishedVersion!.versionCode }} ({{ latestVersion.versionCode }})
        <span class="tag tag-warning">Has changes</span>
      </template>
      <template v-else>
        Version {{ latestVersion.versionCode }}
        <span
          class="tag"
          :class="latestVersion.publishState === 'PUBLISHED' ? 'tag-success' : 'tag-info'"
        >
          {{ latestVersion.publishState === 'PUBLISHED' ? 'Published' : 'Draft' }}
        </span>
      </template>
    </p>
    <div class="actions">
      <ButtonLink component="RouterLink" :to="`/reference-data-objects/${id}`">
        Explore <ArrowRightIcon aria-hidden="true" />
      </ButtonLink>
      <ButtonLink
        v-if="userRole === 'operationalEntity'"
        component="RouterLink"
        :to="{ path: `/reference-data-objects/${id}`, query: { tab: 'edit' } }"
        buttonStyle="secondary"
      >
        Edit
      </ButtonLink>
      <span
        v-if="userRole === 'operationalEntity'"
        class="delete-slot"
        :title="!canDeleteObject ? 'Remove all fields before deleting this object' : undefined"
      >
        <ButtonLink
          component="button"
          buttonStyle="error-secondary"
          :disabled="!canDeleteObject"
          @click="deleteObject"
        >
          Delete
        </ButtonLink>
      </span>
    </div>
  </article>
</template>

<style scoped>
.reference-data-object-card {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
  height: 100%;
  padding: var(--spacing-xlg);
  transition: var(--theme-transition);
}

.reference-data-object-card:hover {
  border-color: var(--border-outline);
}

.card-head {
  display: flex;
  align-items: flex-start;
  gap: var(--spacing);
}

.icon-tile {
  display: flex;
  flex: none;
  align-items: center;
  justify-content: center;
  width: 2.5rem;
  height: 2.5rem;
  border-radius: var(--radius-sm);
  background-color: var(--surface-container-highest);
  color: var(--surface-primary);
}

.icon-tile svg {
  width: 1.25rem;
  height: 1.25rem;
}

.title-block {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
  min-width: 0;
}

.name {
  margin: 0;
  font-size: 1.125rem;
  line-height: 1.5rem;
  font-weight: 600;
  overflow-wrap: anywhere;
}

.description {
  flex: 1;
  margin: 0;
  font-size: 0.875rem;
  line-height: 1.25rem;
  color: var(--text-on-surface-variant);
}

.version-info {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--spacing-sm);
  margin: 0;
  padding-top: var(--spacing-md);
  border-top: 1px solid var(--border-outline-variant);
  font-size: 0.875rem;
  color: var(--text-on-surface-variant);
}

.actions {
  display: flex;
  flex-wrap: wrap;
  gap: var(--spacing-sm);
}

.delete-slot {
  margin-left: auto;
}
</style>
