<script setup lang="ts">
import { BASE_URL } from '@/config'

const repositoryUrl = 'https://github.com/eddie-energy/ceeds-s3-federator'

const serviceLinks = [
  { label: 'Architecture', href: 'https://architecture.insieme.energy/' },
  { label: 'GitHub repository', href: repositoryUrl },
  { label: 'API Documentation', href: `${BASE_URL}/swagger-ui.html` },
  { label: 'Privacy Policy', href: 'https://insieme.energy/html/privacy.html' },
  { label: 'Imprint', href: 'https://insieme.energy/html/imprint.html' },
]

const supportLinks = [{ label: 'Report an issue on GitHub', href: `${repositoryUrl}/issues` }]
</script>

<template>
  <footer class="footer">
    <div class="footer-inner">
      <div class="brand">
        <div class="identity">
          <img
            src="/insieme_logo_full.svg"
            alt="INSIEME logo"
            class="logo"
            width="224"
            height="44"
            loading="lazy"
          />
          <p>
            European Reference Data Registry maintains authoritative master data and reference
            identifiers.
          </p>
        </div>
        <div class="funding">
          <img src="/eu_flag.jpg" alt="European Union flag" width="75" height="50" loading="lazy" />
          <p>
            This work has been co-funded by the European Union’s Digital Europe Programme under
            grant agreement No. 101194952.
          </p>
        </div>
      </div>
      <nav class="link-groups" aria-label="Footer">
        <div class="link-group">
          <h2>Service</h2>
          <a
            v-for="link in serviceLinks"
            :key="link.label"
            :href="link.href"
            target="_blank"
            rel="noopener noreferrer"
            >{{ link.label }}</a
          >
        </div>
        <div class="link-group">
          <h2>Support</h2>
          <a
            v-for="link in supportLinks"
            :key="link.label"
            :href="link.href"
            target="_blank"
            rel="noopener noreferrer"
            >{{ link.label }}</a
          >
        </div>
      </nav>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  background-color: var(--surface-container);
  border-top: 1px solid var(--border-outline-variant);
}

.footer-inner {
  box-sizing: border-box;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: var(--spacing-xxl);
  max-width: var(--content-max-width);
  margin: 0 auto;
  padding: var(--spacing-lg) var(--spacing-xxl);
  font-size: 0.875rem;
  line-height: 1rem;
  color: var(--text-on-surface);
}

.brand {
  display: flex;
  flex-wrap: wrap;
  gap: var(--spacing-xxl);
}

.identity {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
  width: 21rem;
  max-width: 100%;
}

.logo {
  display: block;
  width: 14rem;
  max-width: 100%;
  height: auto;
}

.funding {
  display: flex;
  align-items: center;
  gap: var(--spacing-md);
  width: 21rem;
  max-width: 100%;
}

.funding img {
  display: block;
  flex: none;
  width: 75px;
  height: 50px;
}

p {
  margin: 0;
}

.link-groups {
  display: flex;
  flex-wrap: wrap;
  gap: var(--spacing-xxl);
}

.link-group {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}

.link-group h2 {
  margin: 0 0 var(--spacing-xs);
  font-size: 0.875rem;
  font-weight: 600;
}

.link-group a {
  color: var(--text-on-surface);
  text-decoration: none;
}

.link-group a:hover {
  color: var(--text-on-primary-strong);
  text-decoration: underline;
}

@media (max-width: 40rem) {
  .footer-inner {
    padding-inline: var(--spacing-md);
  }
}
</style>
