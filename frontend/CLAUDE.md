# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repo layout

This `frontend/` directory is one module of a larger Gradle multi-project repo (root
`ceeds-backend`). Siblings at the repo root include `backend/` (Java 21 / Spring Boot) and
`api-specs/` (the shared OpenAPI spec `../api-specs/backend-api.yml` that this frontend's
types are generated from). Run all commands below from inside `frontend/`.

## Commands

- `pnpm install` — install dependencies
- `pnpm dev` — start Vite dev server (port 5173)
- `pnpm build` — regenerate API types, type-check, then build (`generate-openapi-schemas` →
  `type-check` → `build-only`); use this (not `build-only` alone) when the API spec may have
  changed
- `pnpm type-check` — `vue-tsc --build --force`
- `pnpm lint` — ESLint (oxlint + vue + typescript rules) with `--fix`
- `pnpm format` — Prettier over `src/`
- `pnpm generate-openapi-schemas` — regenerate `src/schema.d.ts` from `../api-specs/backend-api.yml`
  (config in `redocly.yaml`); run this after the OpenAPI spec changes
- No frontend test runner is configured. New frontend tests should use unit or end-to-end testing.

Root-level Gradle also wires this up: `./gradlew :frontend:build` runs `pnpm run build` via the
Node/pnpm Gradle plugin.

## Architecture

- **API layer (`src/api.ts`)**: all backend calls go through here using `openapi-fetch`, typed
  against the generated `src/schema.d.ts`. Each function wraps a single endpoint and returns
  `{ data?, error?, response }`. Never hand-edit `schema.d.ts` — it's regenerated from the OpenAPI
  spec. `BASE_URL` (from `src/config.ts`) resolves to `THYMELEAF_PUBLIC_URL` (injected server-side,
  see below) or falls back to `VITE_BASE_URL` from `.env` for local dev.
- **State (`src/stores/*.ts`)**: no Pinia — state is plain module-level `ref()`s exported directly
  (e.g. `referenceDataObjects`, `referenceDataObject` in `stores/referenceDataObject.ts`,
  `userRole` in `stores/userInfo.ts`, populated from `GET /api/me`). Views call the paired `update*()` function to refetch and
  mutate the ref; components import and read the ref directly rather than receiving it as a prop.
  `main.ts` eagerly loads `referenceDataObjects` before mounting.
- **Routing (`src/router/index.ts`)**: route guards read `userRole.value` directly (e.g. the
  create-object route redirects to `dashboard` unless `userRole === 'operationalEntity'`). Role-gating
  in views (tabs, buttons) mirrors this same `userRole` check rather than a central permissions
  module.
- **Server-injected config (`index.html`, `env.d.ts`, `src/config.ts`)**: the app is served from a
  Spring Boot Thymeleaf template. `index.html` has Thymeleaf comment-blocks injecting
  `THYMELEAF_PUBLIC_URL` / `THYMELEAF_KEYCLOAK_*` globals at render time (declared in `env.d.ts`);
  these are `undefined` in plain local dev, where `.env`'s `VITE_*` values are used instead.
  `src/config.ts` owns `BASE_URL` and exists to keep `api.ts` and `keycloak.ts` from importing each
  other in a cycle.
- **Auth (`src/keycloak.ts`, `src/main.ts`, `src/api.ts`, `src/stores/userInfo.ts`)**: `main.ts`
  awaits `initAuth()` (Keycloak `check-sso`) and then mounts **whether or not** you are signed in —
  anonymous visitors browse as `viewer`. `keycloak.ts` also exports `login()`, `register()`,
  `logout()` and `isAuthenticated()`; the top navbar (`AppNavbar.vue`) shows Sign In / Create Account
  or the username plus Sign Out. `api.ts` refreshes the token only when authenticated and attaches `Authorization:
  Bearer …` when there is one — reads work without it, writes answer 401/403. The role comes from
  `GET /api/me` via `updateUserInfo()`; `userRole` is `viewer | participant | ndsf | coordinatingNdsf | operationalEntity`
  and per-nation NDSF scope is enforced by the backend, not the UI. Local Keycloak is the compose
  container on :8081 (realm `ceeds`, client `ceeds-frontend`, user `ceeds`/`ceeds`). Coordinating
  NDSFs retain assigned NDSF maintenance rights and access `/management/responsibilities` with
  nation choices from `coordinatingNdsfNations`; user and organization settings remain Operational Entity only.
- **Styling**: no component library — `src/assets/main.css` implements the INSIEME Design System
  (Figma) as CSS custom properties named after its semantic tokens (`--surface-primary`,
  `--text-on-surface-variant`, `--border-outline`, …) plus spacing/radius scales and shared classes
  (`.card`, `.tag` with `tag-info`/`tag-success`/`tag-warning`/`tag-error`, `.alert`, `.page-title`).
  Status mapping: Draft → info tag, Published → success, Has changes → warning. Components use scoped
  `<style>` blocks that consume these variables; use the semantic tokens rather than hardcoding
  values or the legacy aliases (`--teal`, `--dark`, `--error`, …) kept for older code. Font is Aptos
  with system fallbacks (not self-hosted).
- **Domain model**: a `ReferenceDataObject` has one or more `versions`, each with a
  `publishState` (`DRAFT`/`PUBLISHED`) and a list of `fields`. `viewer` and `participant` only ever
  see `PUBLISHED` versions/objects — the backend filters drafts out; `ndsf` also sees drafts (it adds
  its national fields to them); `operationalEntity` can create objects, start new draft versions,
  add fields (`FieldForm.vue`), and publish.

## Conventions

- No semicolons, single quotes, 100-char print width (Prettier, `.prettierrc.json`); formatting
  is auto-applied on save in VS Code and via `pnpm lint`/`pnpm format`.
- `@/` resolves to `src/` (see `vite.config.ts`).
- SVGs are imported as Vue components via `vite-svg-loader`, colorized with `currentColor`
  (SVGO `convertColors` config in `vite.config.ts`) — style icon color via CSS `color`, not by
  editing the SVG.
- Commit messages must start with an issue reference (`#123`, `GH-123`, `gh-123`) or `NOISSUE`
  (enforced by CI on non-`main` branches, `.github/workflows/commit-check.yml` at the repo root).
