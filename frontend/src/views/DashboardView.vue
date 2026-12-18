<script lang="ts" setup>
import ReferenceDataObjectCard from '@/components/ReferenceDataObjectCard.vue'
import { referenceDataObjects, updateReferenceDataObjects } from '@/stores/referenceDataObject'
import ButtonLink from '@/components/ButtonLink.vue'
import PlusIcon from '@/assets/icons/PlusIcon.svg'
import CodeIcon from '@/assets/icons/CodeIcon.svg'
import ExternalLinkIcon from '@/assets/icons/ExternalLinkIcon.svg'
import { BASE_URL } from '@/config'
import { userRole } from '@/stores/userInfo'
import useToast from '@/composables/useToast'
import { computed, onMounted, ref, watch } from 'vue'
import PaginationBar from '@/components/PaginationBar.vue'
import type { components } from '@/schema'

onMounted(async () => {
  const { error } = await updateReferenceDataObjects()
  if (error) {
    useToast().danger(error.message ?? 'Failed to load reference data objects')
  }
})

const visibleReferenceDataObjects = computed(() =>
  userRole.value === 'operationalEntity'
    ? referenceDataObjects.value
    : referenceDataObjects.value?.filter((referenceDataObject) =>
        referenceDataObject.versions.some((version) => version.publishState === 'PUBLISHED'),
      ),
)

type Category = components['schemas']['ReferenceDataObjectCategory']
const categoryFilter = ref<Category>()
const categoryFilters: { value: Category | undefined; label: string }[] = [
  { value: undefined, label: 'All' },
  { value: 'ROLE', label: 'Role' },
  { value: 'SERVICE', label: 'Service' },
]

const filteredReferenceDataObjects = computed(() =>
  (visibleReferenceDataObjects.value ?? []).filter(
    (object) => !categoryFilter.value || object.category === categoryFilter.value,
  ),
)

const cardsPerPage = ref(12)
const cardPage = ref(1)

const pagedReferenceDataObjects = computed(() =>
  filteredReferenceDataObjects.value.slice(
    (cardPage.value - 1) * cardsPerPage.value,
    cardPage.value * cardsPerPage.value,
  ),
)

watch(categoryFilter, () => {
  cardPage.value = 1
})

watch(
  () => filteredReferenceDataObjects.value.length,
  (length) => {
    cardPage.value = Math.min(cardPage.value, Math.max(1, Math.ceil(length / cardsPerPage.value)))
  },
)

const swaggerUrl = `${BASE_URL}/swagger-ui.html`
</script>

<template>
  <main class="dashboard">
    <h1 class="page-title">S3 - CEEDS Reference Data Registry</h1>
    <section class="section" aria-labelledby="reference-data-objects-heading">
      <header class="section-header">
        <div class="section-heading">
          <h2 id="reference-data-objects-heading">Reference Data Objects</h2>
          <div class="category-filters" role="group" aria-label="Filter by category">
            <button
              v-for="filter in categoryFilters"
              :key="filter.label"
              type="button"
              class="filter-chip"
              :class="{ selected: categoryFilter === filter.value }"
              :aria-pressed="categoryFilter === filter.value"
              @click="categoryFilter = filter.value"
            >
              {{ filter.label }}
            </button>
          </div>
        </div>
        <ButtonLink
          v-if="userRole === 'operationalEntity'"
          component="RouterLink"
          to="/reference-data-objects/create"
        >
          <PlusIcon aria-hidden="true" />Create new
        </ButtonLink>
      </header>
      <div v-if="filteredReferenceDataObjects.length" class="card-grid">
        <ReferenceDataObjectCard
          v-for="referenceDataObject in pagedReferenceDataObjects"
          :key="referenceDataObject.id"
          v-bind="referenceDataObject"
        />
      </div>
      <p v-else class="empty">No reference data objects in this category.</p>
      <PaginationBar
        v-model:page="cardPage"
        v-model:page-size="cardsPerPage"
        :total="filteredReferenceDataObjects.length"
      />
    </section>
    <section class="section" aria-labelledby="developers-heading">
      <h2 id="developers-heading">Developers</h2>
      <a class="link-card" :href="swaggerUrl" target="_blank" rel="noopener noreferrer">
        <CodeIcon class="link-card-icon" aria-hidden="true" />
        <span class="link-card-text">
          <strong>Application Programmable Interface (API)</strong>
          <span class="link-card-link">Open Swagger UI</span>
        </span>
        <ExternalLinkIcon class="link-card-icon" aria-hidden="true" />
      </a>
    </section>
  </main>
</template>

<style scoped>
.dashboard {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xxxl);
}

.section {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-lg);
}

.section h2 {
  margin: 0;
  font-size: 1.5rem;
  line-height: 1.75rem;
  font-weight: 600;
}

.section-header {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  justify-content: space-between;
  gap: var(--spacing-md);
}

.section-heading {
  display: flex;
  flex-direction: column;
  gap: var(--spacing);
}

.category-filters {
  display: flex;
  flex-wrap: wrap;
  gap: var(--spacing-sm);
}

.filter-chip {
  box-sizing: border-box;
  height: 2rem;
  padding: 0 0.875rem;
  border: 1px solid var(--border-outline);
  border-radius: var(--radius-pill);
  background: var(--surface-container);
  color: var(--text-on-surface-variant-high);
  font-family: inherit;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: var(--theme-transition);
}

.filter-chip:hover {
  border-color: var(--border-primary);
  background: var(--surface-primary-container);
  color: var(--text-on-primary-strong);
}

.filter-chip.selected {
  border-color: var(--surface-primary);
  background: var(--surface-primary);
  color: var(--text-on-primary);
}

.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(min(20rem, 100%), 1fr));
  gap: var(--spacing-lg);
}

.empty {
  margin: 0;
  color: var(--text-on-surface-variant);
}

.link-card {
  display: flex;
  align-items: center;
  gap: var(--spacing-md);
  max-width: 35rem;
  padding: var(--spacing-md) var(--spacing-lg);
  border: 1px solid var(--border-primary);
  border-radius: var(--radius-sm);
  background-color: var(--surface-primary-container);
  color: var(--text-on-surface);
  text-decoration: none;
  transition: var(--theme-transition);
}

.link-card:hover {
  border-color: var(--border-primary-strong);
  background-color: var(--surface-container-highest);
  color: var(--text-on-surface);
}

.link-card-icon {
  flex: none;
  width: 1.25rem;
  height: 1.25rem;
  color: var(--surface-primary);
}

.link-card-text {
  display: flex;
  flex: 1;
  flex-direction: column;
  gap: var(--spacing-xs);
}

.link-card-text strong {
  font-weight: 600;
}

.link-card-link {
  font-size: 0.875rem;
  color: var(--text-on-primary-variant);
  text-decoration: underline;
}
</style>
