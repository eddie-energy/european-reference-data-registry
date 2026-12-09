<script setup lang="ts">
import ButtonLink from '@/components/ButtonLink.vue'
import CustomSelect from '@/components/CustomSelect.vue'
import { computed, ref } from 'vue'
import type { components } from '@/schema'
import { assignResponsibility, removeResponsibility, updateOrganization } from '@/api'
import { referenceDataObjects } from '@/stores/referenceDataObject'
import { coordinatingNdsfNations, mayManageResponsibilities, userRole } from '@/stores/userInfo'
import { nationFlag, nations } from '@/constants/nations'
import { useConfirmDialog } from '@/composables/confirm-dialog'
import useToast from '@/composables/useToast'
import { organizationRoleLabels } from '@/constants/organizationRoles'

type Nation = components['schemas']['Nation']
type Role = components['schemas']['OrganizationRole']

const { organization } = defineProps<{
  organization: components['schemas']['ManagedOrganizationDto']
}>()

const emit = defineEmits<{ changed: []; close: [] }>()

const roles = ref<Role[]>([...organization.roles])
const hasNdsfRole = computed(() => roles.value.some((role) => role !== 'OPERATIONAL_ENTITY'))
const selectedNations = ref<Nation[]>([...organization.nations])
const newObjectId = ref(referenceDataObjects.value?.[0]?.id ?? '')
const nationOptions = computed(() =>
  userRole.value === 'operationalEntity'
    ? nations
    : nations.filter((nation) => coordinatingNdsfNations.value.includes(nation.value)),
)
const newNations = ref<Nation[]>([])
const saving = ref(false)
const errorMessage = ref('')
const { confirm } = useConfirmDialog()
const { success } = useToast()

const isNdsf = computed(() => organization.roles.some((role) => role !== 'OPERATIONAL_ENTITY'))
const mayEditSettings = computed(
  () => userRole.value === 'operationalEntity' && organization.editable,
)
const visibleResponsibilities = computed(() =>
  organization.responsibilities.filter((item) =>
    nationOptions.value.some((nation) => nation.value === item.nation),
  ),
)

const unassignedNations = computed(() =>
  newNations.value.filter(
    (nation) =>
      !organization.responsibilities.some(
        (item) => item.referenceDataObjectId === newObjectId.value && item.nation === nation,
      ),
  ),
)
const responsibilityGroups = computed(() => {
  const groups = new Map<string, components['schemas']['OrganizationResponsibilityDto'][]>()
  for (const item of visibleResponsibilities.value) {
    const group = groups.get(item.referenceDataObjectId) ?? []
    group.push(item)
    groups.set(item.referenceDataObjectId, group)
  }
  return [...groups].map(([objectId, items]) => ({ objectId, items }))
})

const alreadyAssigned = computed(
  () => newNations.value.length > 0 && !unassignedNations.value.length,
)

const objectName = (id: string) =>
  referenceDataObjects.value?.find((object) => object.id === id)?.name ?? id

const run = async (action: () => Promise<{ message?: string } | undefined>, done: string) => {
  saving.value = true
  errorMessage.value = ''
  try {
    const error = await action()
    if (error) {
      errorMessage.value = error.message ?? 'Request failed'
      return false
    }
    emit('changed')
    success(done)
    return true
  } catch (error) {
    errorMessage.value = error instanceof Error ? error.message : 'Request failed'
    return false
  } finally {
    saving.value = false
  }
}

const save = async () => {
  const saved = await run(
    async () =>
      (
        await updateOrganization(organization.id, {
          roles: roles.value,
          nations: hasNdsfRole.value ? selectedNations.value : [],
        })
      ).error,
    'Organization updated',
  )
  if (saved) emit('close')
}

const assign = async () => {
  const toAssign = unassignedNations.value.filter((nation) =>
    nationOptions.value.some((option) => option.value === nation),
  )
  if (!newObjectId.value || !toAssign.length || !mayManageResponsibilities.value) return
  const assigned = await run(async () => {
    for (const nation of toAssign) {
      const { error } = await assignResponsibility(newObjectId.value, {
        organizationId: organization.id,
        nation,
      })
      if (error) return error
    }
    return undefined
  }, 'Responsibility assigned')
  if (assigned) newNations.value = []
}

const remove = async (item: components['schemas']['OrganizationResponsibilityDto']) => {
  if (!(await confirm('Remove responsibility', 'Remove this object and nation assignment?'))) {
    return
  }
  await run(
    async () =>
      (await removeResponsibility(item.referenceDataObjectId, organization.id, item.nation)).error,
    'Responsibility removed',
  )
}
</script>

<template>
  <div class="organization-edit">
    <form v-if="mayEditSettings" id="organization-form" class="section" @submit.prevent="save">
      <fieldset>
        <legend>Roles</legend>
        <label v-for="(label, role) in organizationRoleLabels" :key="role" class="check">
          <input v-model="roles" type="checkbox" :value="role" />
          {{ label }}
        </label>
      </fieldset>
      <div v-if="hasNdsfRole" class="field">
        <span>Nations</span>
        <CustomSelect
          v-model="selectedNations"
          :options="nations"
          placeholder="Select nations"
          multiple
        />
      </div>
      <p v-else-if="organization.responsibilities.length" class="hint">
        Removing all NDSF roles removes this organization's responsibilities.
      </p>
      <div class="actions">
        <ButtonLink type="submit" button-style="primary" :disabled="saving || !roles.length"
          >Save</ButtonLink
        >
        <ButtonLink
          type="button"
          button-style="secondary"
          :disabled="saving"
          @click="emit('close')"
        >
          Cancel
        </ButtonLink>
      </div>
    </form>

    <section class="section">
      <h2>Responsibilities</h2>
      <p v-if="!visibleResponsibilities.length" class="hint">No responsibilities assigned.</p>
      <table v-else>
        <thead>
          <tr>
            <th>Object</th>
            <th>Nations</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="group in responsibilityGroups" :key="group.objectId">
            <td>{{ objectName(group.objectId) }}</td>
            <td>
              <ul class="nation-tags">
                <li v-for="item in group.items" :key="item.nation" class="tag tag-info">
                  {{ nationFlag(item.nation) }} {{ item.nation }}
                  <button
                    type="button"
                    class="tag-remove"
                    :aria-label="`Remove ${item.nation}`"
                    :disabled="saving || !mayManageResponsibilities"
                    @click="remove(item)"
                  >
                    ×
                  </button>
                </li>
              </ul>
            </td>
          </tr>
        </tbody>
      </table>

      <p v-if="!isNdsf" class="hint">
        Only NDSF and coordinating NDSF organizations can hold responsibilities.
      </p>
      <p v-else-if="!mayManageResponsibilities || !nationOptions.length" class="hint">
        No nations available for responsibility management.
      </p>
      <p v-else-if="!referenceDataObjects?.length" class="hint">
        No reference data objects exist yet.
      </p>
      <form v-else class="add" @submit.prevent="assign">
        <label>
          Object
          <select v-model="newObjectId" required>
            <option v-for="object in referenceDataObjects" :key="object.id" :value="object.id">
              {{ object.name }}
            </option>
          </select>
        </label>
        <div class="field">
          <span>Nations</span>
          <CustomSelect
            v-model="newNations"
            :options="nationOptions"
            placeholder="Select nations"
            multiple
          />
        </div>
        <ButtonLink
          type="submit"
          button-style="primary"
          :disabled="saving || !unassignedNations.length"
        >
          Assign
        </ButtonLink>
      </form>
      <p v-if="isNdsf && alreadyAssigned" class="hint">
        {{ newNations.length > 1 ? 'These assignments already exist.' : 'This assignment already exists.' }}
      </p>
    </section>

    <p v-if="errorMessage" role="alert" class="error">{{ errorMessage }}</p>
  </div>
</template>

<style scoped>
.organization-edit {
  display: grid;
  gap: var(--spacing-xlg);
}

.section {
  display: grid;
  gap: var(--spacing-sm);
}

fieldset {
  display: grid;
  gap: var(--spacing-xs);
  margin: 0;
  padding: var(--spacing-sm) var(--spacing-md);
  border: 1px solid var(--input-border-color);
  border-radius: var(--default-border-radius);
}

label,
.field {
  display: grid;
  gap: var(--spacing-xs);
}

.nation-tags {
  display: flex;
  flex-wrap: wrap;
  gap: var(--spacing-xs);
  margin: 0;
  padding: 0;
  list-style: none;
}

.tag-remove {
  padding: 0 var(--spacing-xs);
  border: 0;
  background: none;
  color: inherit;
  font: inherit;
  cursor: pointer;
}

.tag-remove:disabled {
  cursor: not-allowed;
  opacity: 0.5;
}

.check {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
}

h2,
p {
  margin: 0;
}

table {
  border-collapse: collapse;
  text-align: left;
}

th,
td {
  padding: var(--spacing-sm);
  border-bottom: 1px solid var(--border-color);
}

.add {
  display: flex;
  flex-wrap: wrap;
  align-items: end;
  gap: var(--spacing-md);
}

.actions {
  display: flex;
  gap: var(--spacing-sm);
}

.hint {
  color: var(--text-on-surface-variant);
}

.error {
  color: var(--text-error);
}
</style>
