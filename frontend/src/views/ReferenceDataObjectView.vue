<script lang="ts" setup>
import { useHead } from '@unhead/vue'
import { referenceDataObject, updateReferenceDataObject } from '@/stores/referenceDataObject'
import { computed, onMounted, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { isNdsf, maintainableNations, userRole } from '@/stores/userInfo'
import ReferenceDataEntryTable from '@/components/ReferenceDataEntryTable.vue'
import ReferenceDataObjectEditor from '@/components/ReferenceDataObjectEditor.vue'
import ButtonLink from '@/components/ButtonLink.vue'
import TabBar from '@/components/TabBar.vue'
import ExternalLinkIcon from '@/assets/icons/ExternalLinkIcon.svg'
import { functionalBuildingBlockLabels } from '@/constants/functionalBuildingBlocks'

const { id } = defineProps<{ id: string }>()
const route = useRoute()
const router = useRouter()

const loading = ref(true)
const errorMessage = ref('')

const parseVersionCode = (raw: unknown): number | undefined => {
  const parsed = typeof raw === 'string' ? Number(raw) : Number.NaN
  return Number.isFinite(parsed) ? parsed : undefined
}

const selectedVersionCode = ref<number>()

const load = async () => {
  loading.value = true
  errorMessage.value = ''
  selectedVersionCode.value = parseVersionCode(route.query.version)
  const { error } = await updateReferenceDataObject(id)
  if (error) {
    errorMessage.value = error.message ?? 'Failed to load this reference data object'
  }
  loading.value = false
}

onMounted(load)
watch(() => id, load)

const currentObject = computed(() =>
  referenceDataObject.value?.id === id ? referenceDataObject.value : undefined,
)

useHead({ title: () => currentObject.value?.name })

const mayEditVersions = computed(
  () =>
    userRole.value === 'operationalEntity' || (isNdsf.value && maintainableNations(id).length > 0),
)

const visibleVersions = computed(() => {
  const versions = currentObject.value?.versions ?? []
  return mayEditVersions.value
    ? versions
    : versions.filter((version) => version.publishState === 'PUBLISHED')
})

const browseVersion = computed(() => {
  const versions = visibleVersions.value
  if (mayEditVersions.value && selectedVersionCode.value != null) {
    const match = versions.find((version) => version.versionCode === selectedVersionCode.value)
    if (match) return match
  }
  return versions[versions.length - 1]
})

const isLatestBrowseVersion = computed(
  () => browseVersion.value?.id === visibleVersions.value[visibleVersions.value.length - 1]?.id,
)

const versionSwitchModel = computed<number | undefined>({
  get: () => selectedVersionCode.value ?? browseVersion.value?.versionCode,
  set: (value) => {
    selectedVersionCode.value = value
  },
})

type TabKey = 'browse' | 'api' | 'process' | 'edit'

const initialTab = (): TabKey =>
  route.query.tab === 'edit' && mayEditVersions.value ? 'edit' : 'browse'

const activeTab = ref<TabKey>(initialTab())

const visibleTabs = computed(() => {
  const tabs: { id: TabKey; label: string }[] = [
    { id: 'browse', label: 'Browse' },
    { id: 'api', label: 'API' },
    { id: 'process', label: 'Process' },
  ]
  if (mayEditVersions.value) {
    tabs.push({ id: 'edit', label: 'Edit' })
  }
  return tabs
})

const activeTabModel = computed<string>({
  get: () => activeTab.value,
  set: (value) => {
    activeTab.value = value as TabKey
  },
})

const latestPublishState = computed(
  () => visibleVersions.value[visibleVersions.value.length - 1]?.publishState,
)

watch(userRole, () => {
  if (activeTab.value === 'edit' && !mayEditVersions.value) {
    activeTab.value = 'browse'
  }
  if (!mayEditVersions.value) {
    selectedVersionCode.value = undefined
  }
})

watch([activeTab, selectedVersionCode], ([tab, version]) => {
  const { version: _current, ...rest } = route.query
  router.replace({
    query:
      version == null
        ? { ...rest, tab }
        : {
            ...rest,
            tab,
            version: String(version),
          },
  })
})
</script>

<template>
  <main class="reference-data-object">
    <template v-if="currentObject">
      <nav class="breadcrumb" aria-label="Breadcrumb">
        <RouterLink to="/">S3 Reference Data Registry</RouterLink>
        <span aria-hidden="true">/</span>
        <span aria-current="page">{{ currentObject.name }}</span>
      </nav>
      <header class="object-header">
        <div class="object-heading">
          <div class="title-row">
            <h1 class="page-title">{{ currentObject.name }}</h1>
            <span v-if="mayEditVersions && latestPublishState === 'DRAFT'" class="tag tag-info">
              Draft
            </span>
          </div>
          <p class="page-subtitle">{{ currentObject.description }}</p>
          <p v-if="currentObject.buildingBlock" class="building-block">
            Functional building block:
            <a
              v-if="currentObject.buildingBlockUrl"
              :href="currentObject.buildingBlockUrl"
              target="_blank"
              rel="noopener noreferrer"
              >{{ functionalBuildingBlockLabels[currentObject.buildingBlock] }}</a
            >
            <span v-else>{{ functionalBuildingBlockLabels[currentObject.buildingBlock] }}</span>
          </p>
        </div>
        <ButtonLink
          v-if="activeTab === 'browse' && browseVersion?.s2Link"
          component="a"
          :href="browseVersion.s2Link"
          target="_blank"
          rel="noopener noreferrer"
          buttonStyle="secondary"
        >
          <ExternalLinkIcon aria-hidden="true" />S2 message model
        </ButtonLink>
      </header>

      <TabBar v-model="activeTabModel" :tabs="visibleTabs" />

      <section
        v-if="activeTab === 'browse'"
        id="panel-browse"
        role="tabpanel"
        aria-labelledby="tab-browse"
        class="panel"
      >
        <div v-if="mayEditVersions && visibleVersions.length > 1" class="version-switch">
          <label for="versionSelect">Version</label>
          <select id="versionSelect" v-model.number="versionSwitchModel">
            <option
              v-for="version in [...visibleVersions].reverse()"
              :key="version.id"
              :value="version.versionCode"
            >
              Version {{ version.versionCode }} ({{
                version.publishState === 'PUBLISHED' ? 'Published' : 'Draft'
              }})
            </option>
          </select>
        </div>
        <ReferenceDataEntryTable
          v-if="browseVersion"
          :id
          :version="browseVersion"
          :editable="
            isLatestBrowseVersion &&
            (userRole === 'operationalEntity' ||
              (isNdsf &&
                maintainableNations(id).length > 0 &&
                browseVersion.publishState === 'PUBLISHED'))
          "
        />
      </section>

      <section
        v-else-if="activeTab === 'api' || activeTab === 'process'"
        :id="`panel-${activeTab}`"
        role="tabpanel"
        :aria-labelledby="`tab-${activeTab}`"
        class="panel"
      >
        <div class="card coming-soon">
          <p>Coming soon.</p>
        </div>
      </section>

      <section
        v-else-if="activeTab === 'edit' && mayEditVersions"
        id="panel-edit"
        role="tabpanel"
        aria-labelledby="tab-edit"
        class="panel"
      >
        <ReferenceDataObjectEditor :id />
      </section>
    </template>
    <p v-else-if="loading" class="state-message">Loading…</p>
    <p v-else-if="errorMessage" class="state-message error">{{ errorMessage }}</p>
    <p v-else class="state-message">Reference data object not found.</p>
  </main>
</template>

<style scoped>
.reference-data-object {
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

.object-header {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  justify-content: space-between;
  gap: var(--spacing-md);
}

.object-heading {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}

.title-row {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--spacing);
}

.building-block {
  margin: 0;
  font-size: 0.875rem;
  color: var(--text-on-surface-variant-high);
}

.panel {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xlg);
}

.coming-soon {
  padding: var(--spacing-xlg);
}

.coming-soon p {
  margin: 0;
  color: var(--text-on-surface-variant);
}

.state-message {
  color: var(--text-on-surface-variant);
}

.state-message.error {
  color: var(--text-error);
}

.version-switch {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
  width: fit-content;
  font-size: 0.875rem;
  font-weight: 600;
  color: var(--text-on-surface-variant-high);
}

.version-switch select {
  min-width: 14rem;
}
</style>
