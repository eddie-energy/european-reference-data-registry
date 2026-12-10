<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { useHead } from '@unhead/vue'
import AlertToastList from './components/AlertToastList.vue'
import AppFooter from './components/AppFooter.vue'
import AppNavbar from './components/AppNavbar.vue'
import BetaBanner from './components/BetaBanner.vue'
import ConfirmDialog from './components/ConfirmDialog.vue'

const route = useRoute()

useHead({
  titleTemplate: (title) => (title ? `${title} | CEEDS Reference Data` : 'CEEDS Reference Data'),
})
useHead(computed(() => (route.meta.title ? { title: route.meta.title } : {})))
</script>

<template>
  <ConfirmDialog />
  <AlertToastList />
  <div class="app-shell">
    <AppNavbar />
    <BetaBanner />
    <RouterView v-slot="{ Component }">
      <Transition mode="out-in">
        <component :is="Component" class="page" />
      </Transition>
    </RouterView>
    <AppFooter />
  </div>
</template>

<style scoped>
.v-enter-active,
.v-leave-active {
  transition: opacity 0.3s ease;
}

.v-enter-from,
.v-leave-to {
  opacity: 0;
}

.app-shell {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
}

.page {
  box-sizing: border-box;
  flex: 1;
  width: 100%;
  max-width: var(--content-max-width);
  margin: 0 auto;
  padding: var(--spacing-xxl) var(--spacing-xxl) var(--spacing-xxxl);
}

@media (max-width: 40rem) {
  .page {
    padding-inline: var(--spacing-md);
  }
}
</style>
