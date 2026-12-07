<script lang="ts" setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'
import { mayManageResponsibilities, userRole, username } from '@/stores/userInfo'
import { isAuthenticated, login, logout, register } from '@/keycloak'
import { BASE_URL } from '@/config'
import ButtonLink from './ButtonLink.vue'
import DashboardIcon from '@/assets/icons/DashboardIcon.svg'
import UsersIcon from '@/assets/icons/UsersIcon.svg'
import ShieldCheckIcon from '@/assets/icons/ShieldCheckIcon.svg'
import CodeIcon from '@/assets/icons/CodeIcon.svg'
import UserIcon from '@/assets/icons/UserIcon.svg'
import LoginIcon from '@/assets/icons/LoginIcon.svg'
import LogoutIcon from '@/assets/icons/LogoutIcon.svg'

const swaggerUrl = `${BASE_URL}/swagger-ui.html`

const ROLE_LABELS = {
  viewer: 'Viewer',
  participant: 'Participant',
  ndsf: 'NDSF',
  coordinatingNdsf: 'Coordinating NDSF',
  operationalEntity: 'Operational Entity',
}

const route = useRoute()
const homeActive = computed(() => !route.path.startsWith('/management'))

const authenticated = computed(() => isAuthenticated())
const roleLabel = computed(() => ROLE_LABELS[userRole.value])
</script>

<template>
  <header class="navbar">
    <div class="navbar-inner">
      <RouterLink to="/" class="logo" aria-label="INSIEME home">
        <img src="/insieme_logo_compact.svg" alt="INSIEME" width="96" height="32" />
      </RouterLink>

      <nav class="nav-items" aria-label="Main">
        <RouterLink to="/" class="nav-item" :class="{ active: homeActive }">
          <DashboardIcon aria-hidden="true" />Home
        </RouterLink>
        <RouterLink
          v-if="userRole === 'operationalEntity'"
          to="/management/users"
          class="nav-item"
          active-class="active"
        >
          <UsersIcon aria-hidden="true" />User Management
        </RouterLink>
        <RouterLink
          v-if="mayManageResponsibilities"
          to="/management/responsibilities"
          class="nav-item"
          active-class="active"
        >
          <ShieldCheckIcon aria-hidden="true" />Responsibilities
        </RouterLink>
        <a :href="swaggerUrl" target="_blank" rel="noopener noreferrer" class="nav-item">
          <CodeIcon aria-hidden="true" />API
        </a>
      </nav>

      <div class="account">
        <template v-if="authenticated">
          <div class="account-chip">
            <span class="avatar" aria-hidden="true"><UserIcon /></span>
            <span class="account-text">
              <span class="account-name">{{ username }}</span>
              <span class="account-role">{{ roleLabel }}</span>
            </span>
          </div>
          <ButtonLink component="button" buttonStyle="secondary" @click="logout">
            <LogoutIcon aria-hidden="true" />Sign Out
          </ButtonLink>
        </template>
        <template v-else>
          <span class="account-role">Browsing as {{ roleLabel }}</span>
          <ButtonLink component="button" buttonStyle="secondary" @click="register">
            Create Account
          </ButtonLink>
          <ButtonLink component="button" @click="login">
            <LoginIcon aria-hidden="true" />Sign In
          </ButtonLink>
        </template>
      </div>
    </div>
  </header>
</template>

<style scoped>
.navbar {
  position: sticky;
  top: 0;
  z-index: 3;
  background-color: var(--surface-container);
  border-bottom: 1px solid var(--border-outline-variant);
}

.navbar-inner {
  box-sizing: border-box;
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--spacing-md);
  max-width: var(--content-max-width);
  margin: 0 auto;
  padding: var(--spacing) var(--spacing-xxl);
}

.logo {
  display: flex;
  margin-right: var(--spacing-md);
  border-radius: var(--radius-sm);
}

.logo img {
  display: block;
  width: auto;
  height: 2rem;
}

.nav-items {
  display: flex;
  flex-wrap: wrap;
  gap: var(--spacing-sm);
  flex: 1 1 auto;
}

.nav-item {
  box-sizing: border-box;
  display: inline-flex;
  align-items: center;
  gap: var(--spacing-sm);
  min-height: 2.75rem;
  padding: 0 0.875rem;
  border: 1px solid var(--border-outline);
  border-radius: var(--radius-sm);
  background-color: var(--surface-container);
  color: var(--text-on-surface-variant-high);
  font-size: 0.875rem;
  font-weight: 600;
  text-decoration: none;
  transition: var(--theme-transition);
}

.nav-item:hover {
  background-color: var(--surface-primary-container);
  border-color: var(--border-primary);
  color: var(--text-on-primary-strong);
}

.nav-item.active {
  background-color: var(--surface-primary);
  border-color: var(--surface-primary);
  color: var(--text-on-primary);
}

.account {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--spacing-sm);
}

.account-chip {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
  padding-right: var(--spacing-sm);
}

.avatar {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 2.75rem;
  height: 2.75rem;
  border-radius: var(--radius-sm);
  background-color: var(--surface-primary);
  color: var(--text-on-primary);
}

.avatar svg {
  width: 1.125rem;
  height: 1.125rem;
}

.account-text {
  display: flex;
  flex-direction: column;
  line-height: 1.125rem;
}

.account-name {
  font-size: 0.875rem;
  font-weight: 600;
}

.account-role {
  font-size: 0.75rem;
  color: var(--text-on-surface-variant);
}

@media (max-width: 40rem) {
  .navbar {
    position: static;
  }

  .navbar-inner {
    padding-inline: var(--spacing-md);
  }
}
</style>
