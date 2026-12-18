<script setup lang="ts">
import ButtonLink from '@/components/ButtonLink.vue'
import { computed, h, ref } from 'vue'
import {
  createColumnHelper,
  getCoreRowModel,
  getFilteredRowModel,
  getPaginationRowModel,
  getSortedRowModel,
  useVueTable,
} from '@tanstack/vue-table'
import type { ColumnDef, SortingState } from '@tanstack/vue-table'
import type { components } from '@/schema'
import {
  managementOrganizations,
  updateManagementOrganizations,
} from '@/stores/managementOrganizations'
import { updateManagementUsers } from '@/stores/managementUsers'
import { referenceDataObjects } from '@/stores/referenceDataObject'
import { mayManageResponsibilities, userRole } from '@/stores/userInfo'
import ModalDialog from '@/components/ModalDialog.vue'
import OrganizationCreateForm from '@/components/OrganizationCreateForm.vue'
import OrganizationEditForm from '@/components/OrganizationEditForm.vue'
import { defaultPageSize } from '@/constants/pagination'
import SortableTable from '@/components/SortableTable.vue'
import PlusIcon from '@/assets/icons/PlusIcon.svg'
import SearchIcon from '@/assets/icons/SearchIcon.svg'
import { nationFlag } from '@/constants/nations'
import { organizationRoleLabels } from '@/constants/organizationRoles'

type ManagedOrganization = components['schemas']['ManagedOrganizationDto']

const errorMessage = ref('')
const search = ref('')
const sorting = ref<SortingState>([{ id: 'name', desc: false }])
const editDialog = ref<InstanceType<typeof ModalDialog>>()
const createDialog = ref<InstanceType<typeof ModalDialog>>()
const editingId = ref('')
const formKey = ref(0)

const editingOrganization = computed(() =>
  managementOrganizations.value.find((organization) => organization.id === editingId.value),
)

const roleLabel = (roles: components['schemas']['OrganizationRole'][]) =>
  roles.map((role) => organizationRoleLabels[role]).join(', ') || '—'

const objectName = (id: string) =>
  referenceDataObjects.value?.find((object) => object.id === id)?.name ?? id

const refresh = async () => {
  const [organizations] = await Promise.all([
    updateManagementOrganizations(),
    ...(userRole.value === 'operationalEntity' ? [updateManagementUsers()] : []),
  ])
  errorMessage.value = organizations.error?.message ?? ''
}

const openEdit = (organizationId: string) => {
  editingId.value = organizationId
  formKey.value++
  editDialog.value?.showModal()
}

const openCreate = () => {
  formKey.value++
  createDialog.value?.showModal()
}

const created = async () => {
  createDialog.value?.close()
  await refresh()
}

const chips = (labels: (string | { label: string; title: string })[]) =>
  labels.length
    ? h(
        'ul',
        { class: 'chips' },
        labels.map((item) => {
          const { label, title } =
            typeof item === 'string' ? { label: item, title: undefined } : item
          return h('li', { key: label, title }, label)
        }),
      )
    : h('span', { class: 'none' }, '—')

const columnHelper = createColumnHelper<ManagedOrganization>()

const columns: ColumnDef<ManagedOrganization, any>[] = [
  columnHelper.accessor('name', {
    header: 'Organization',
    cell: (ctx) => [
      ctx.getValue(),
      ' ',
      h('span', { class: 'none' }, `(${ctx.row.original.alias})`),
    ],
  }),
  columnHelper.accessor((organization) => roleLabel(organization.roles), {
    id: 'role',
    header: 'Roles',
  }),
  columnHelper.accessor(
    (organization) =>
      organization.nations.length ? [...organization.nations].sort().join(', ') : undefined,
    {
      id: 'nations',
      header: 'Nations',
      sortUndefined: 'last',
      cell: (ctx) =>
        chips(
          [...ctx.row.original.nations].sort().map((nation) => `${nationFlag(nation)} ${nation}`),
        ),
    },
  ),
  columnHelper.accessor((organization) => organization.responsibilities.length, {
    id: 'responsibilities',
    header: 'Responsibilities',
    cell: (ctx) => {
      const byObject = new Map<string, ManagedOrganization['nations']>()
      for (const item of ctx.row.original.responsibilities) {
        byObject.set(item.referenceDataObjectId, [
          ...(byObject.get(item.referenceDataObjectId) ?? []),
          item.nation,
        ])
      }
      return chips(
        [...byObject].map(([objectId, objectNations]) => ({
          label: `${objectName(objectId)} · ${objectNations.length} ${objectNations.length === 1 ? 'nation' : 'nations'}`,
          title: [...objectNations]
            .sort()
            .map((nation) => `${nationFlag(nation)} ${nation}`)
            .join(', '),
        })),
      )
    },
  }),
  columnHelper.display({
    id: 'actions',
    header: 'Edit',
    enableSorting: false,
    cell: (ctx) =>
      ctx.row.original.editable || mayManageResponsibilities.value
        ? h(
            ButtonLink,
            {
              component: 'button',
              type: 'button',
              buttonStyle: 'tertiary',
              size: 'compact',
              onClick: () => openEdit(ctx.row.original.id),
            },
            () => (ctx.row.original.editable ? 'Edit' : 'Responsibilities'),
          )
        : h('span', { class: 'none' }, 'Protected'),
  }),
]

const matchesSearch = (organization: ManagedOrganization, query: string) =>
  [
    organization.name,
    organization.alias,
    roleLabel(organization.roles),
    ...organization.nations,
  ].some((value) => value.toLowerCase().includes(query))

const table = useVueTable({
  data: managementOrganizations,
  columns,
  defaultColumn: { sortDescFirst: false },
  getRowId: (row) => row.id,
  getCoreRowModel: getCoreRowModel(),
  getSortedRowModel: getSortedRowModel(),
  getPaginationRowModel: getPaginationRowModel(),
  initialState: { pagination: { pageSize: defaultPageSize } },
  getFilteredRowModel: getFilteredRowModel(),
  globalFilterFn: (row, _columnId, filterValue: string) =>
    matchesSearch(row.original, filterValue.trim().toLowerCase()),
  state: {
    get sorting() {
      return sorting.value
    },
    get globalFilter() {
      return search.value
    },
  },
  onSortingChange: (updater) => {
    sorting.value = typeof updater === 'function' ? updater(sorting.value) : updater
  },
})
</script>

<template>
  <section
    id="panel-organizations"
    role="region"
    aria-label="Organizations and responsibilities"
    class="panel card"
  >
    <div class="toolbar">
      <span class="search-field">
        <SearchIcon aria-hidden="true" />
        <input
          v-model="search"
          type="search"
          placeholder="Search by name, role or nation"
          aria-label="Search organizations"
        />
      </span>
      <ButtonLink
        v-if="userRole === 'operationalEntity'"
        type="button"
        button-style="primary"
        @click="openCreate"
      >
        <PlusIcon aria-hidden="true" />Create organization
      </ButtonLink>
    </div>

    <SortableTable
      :table
      empty-message="No organizations found."
      no-match-message="No organizations match your search."
    />
    <p v-if="errorMessage" role="alert" class="error">{{ errorMessage }}</p>

    <ModalDialog
      v-if="userRole === 'operationalEntity'"
      ref="createDialog"
      title="Create organization"
      size="large"
    >
      <OrganizationCreateForm :key="formKey" @created="created" />
    </ModalDialog>

    <ModalDialog
      ref="editDialog"
      :title="`${editingOrganization?.editable ? 'Edit' : 'Responsibilities for'} ${editingOrganization?.name ?? 'organization'}`"
      size="large"
    >
      <OrganizationEditForm
        v-if="editingOrganization"
        :key="formKey"
        :organization="editingOrganization"
        @changed="refresh"
        @close="editDialog?.close()"
      />
    </ModalDialog>
  </section>
</template>

<style scoped>
.panel {
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

p {
  margin: 0;
}

.toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: var(--spacing-md);
  padding: var(--spacing-md) var(--spacing-xlg);
  border-bottom: 1px solid var(--border-outline-variant);
}

.search-field {
  position: relative;
  display: flex;
  flex: 0 1 24rem;
}

.search-field svg {
  position: absolute;
  top: 50%;
  left: var(--spacing);
  transform: translateY(-50%);
  color: var(--text-on-surface-variant);
  pointer-events: none;
}

.search-field input {
  flex: 1;
  padding-left: 2.25rem;
}

.error {
  padding: var(--spacing-md) var(--spacing-xlg);
  color: var(--text-error);
}
</style>
