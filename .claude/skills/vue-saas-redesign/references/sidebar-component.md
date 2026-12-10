# Reference implementation: sidebar and app shell

A working baseline. Adapt it to the project:

- Convert `<script setup>` to `export default { setup() { ... return {...} } }` if that is the project's style.
- Replace labels with the project's i18n calls (`t('nav.inventory')`).
- Replace the nav items and icons with the real routes.
- Drop the groups if there are fewer than about 7 items. A flat list reads better.

## AppSidebar.vue

```vue
<template>
  <aside
    class="sidebar"
    :class="{ 'is-collapsed': collapsed, 'is-open': mobileOpen }"
    :aria-hidden="isMobile && !mobileOpen ? 'true' : undefined"
  >
    <div class="sidebar-brand">
      <div class="brand-mark" aria-hidden="true">{{ brandInitial }}</div>
      <div v-if="!collapsed" class="brand-text">
        <span class="brand-name">{{ brandName }}</span>
        <span v-if="brandSubtitle" class="brand-subtitle">{{ brandSubtitle }}</span>
      </div>
    </div>

    <nav class="sidebar-nav" aria-label="Main">
      <div v-for="group in groups" :key="group.label || 'default'" class="nav-group">
        <div v-if="group.label && !collapsed" class="nav-group-label">{{ group.label }}</div>
        <router-link
          v-for="item in group.items"
          :key="item.to"
          :to="item.to"
          class="nav-item"
          active-class=""
          exact-active-class=""
          :class="{ 'is-active': isActive(item) }"
          :title="collapsed ? item.label : undefined"
          :aria-label="collapsed ? item.label : undefined"
        >
          <svg class="nav-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor"
               stroke-width="1.75" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path v-for="(d, i) in icons[item.icon]" :key="i" :d="d" />
          </svg>
          <span v-if="!collapsed" class="nav-label">{{ item.label }}</span>
        </router-link>
      </div>
    </nav>

    <div class="sidebar-footer">
      <slot name="footer" />
      <button
        class="collapse-toggle"
        type="button"
        :aria-expanded="!collapsed"
        :aria-label="collapsed ? 'Expand sidebar' : 'Collapse sidebar'"
        @click="$emit('toggle-collapse')"
      >
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75"
             stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path :d="collapsed ? 'M9 18l6-6-6-6' : 'M15 18l-6-6 6-6'" />
        </svg>
      </button>
    </div>
  </aside>
</template>

<script setup>
import { computed } from 'vue'
import { useRoute } from 'vue-router'

const props = defineProps({
  items: { type: Array, required: true },  // [{ to, label, icon, group? }]
  brandName: { type: String, required: true },
  brandSubtitle: { type: String, default: '' },
  collapsed: { type: Boolean, default: false },
  mobileOpen: { type: Boolean, default: false },
  isMobile: { type: Boolean, default: false }
})
defineEmits(['toggle-collapse'])

const route = useRoute()
const brandInitial = computed(() => props.brandName.trim().charAt(0).toUpperCase())

// Preserve item order while grouping; ungrouped items come first under no label
const groups = computed(() => {
  const map = new Map()
  for (const item of props.items) {
    const key = item.group || ''
    if (!map.has(key)) map.set(key, { label: key, items: [] })
    map.get(key).items.push(item)
  }
  return [...map.values()]
})

// '/' must match exactly, otherwise it is a prefix of every route and always looks active
const isActive = (item) =>
  item.to === '/' ? route.path === '/' : route.path === item.to || route.path.startsWith(item.to + '/')

// Stroke icons, 24x24 grid. Each entry is a list of path `d` strings.
const icons = {
  dashboard: ['M3 3h7v9H3z', 'M14 3h7v5h-7z', 'M14 12h7v9h-7z', 'M3 16h7v5H3z'],
  inventory: ['M21 8l-9-5-9 5 9 5 9-5z', 'M3 8v8l9 5 9-5V8', 'M12 13v8'],
  orders: ['M9 4h6a1 1 0 0 1 1 1v1H8V5a1 1 0 0 1 1-1z', 'M8 5H6a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2h-2', 'M8 11h8', 'M8 15h5'],
  finance: ['M3 7a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v10a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z', 'M3 10h18', 'M16 15h2'],
  trend: ['M3 17l6-6 4 4 8-8', 'M14 7h7v7'],
  reports: ['M4 20V10', 'M10 20V4', 'M16 20v-7', 'M2 20h20'],
  users: ['M16 19v-1a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v1', 'M9 10a3 3 0 1 0 0-6 3 3 0 0 0 0 6z', 'M22 19v-1a4 4 0 0 0-3-3.87', 'M16 4.13a3 3 0 0 1 0 5.74'],
  settings: ['M12 15a3 3 0 1 0 0-6 3 3 0 0 0 0 6z', 'M19 12a7 7 0 0 0-.1-1.2l2-1.6-2-3.4-2.4 1a7 7 0 0 0-2-1.2L14 3h-4l-.5 2.6a7 7 0 0 0-2 1.2l-2.4-1-2 3.4 2 1.6a7 7 0 0 0 0 2.4l-2 1.6 2 3.4 2.4-1a7 7 0 0 0 2 1.2L10 21h4l.5-2.6a7 7 0 0 0 2-1.2l2.4 1 2-3.4-2-1.6c.07-.4.1-.8.1-1.2z']
}
</script>

<style scoped>
.sidebar {
  position: sticky;
  top: 0;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--color-sidebar);
  border-right: 1px solid var(--color-border);
  overflow: hidden;
  z-index: var(--z-sidebar);
}
.sidebar-brand {
  display: flex; align-items: center; gap: var(--space-3);
  height: var(--topbar-height);
  padding: 0 var(--space-4);
  border-bottom: 1px solid var(--color-border);
  flex-shrink: 0;
}
.brand-mark {
  width: 32px; height: 32px; flex-shrink: 0;
  display: grid; place-items: center;
  border-radius: var(--radius-md);
  background: var(--color-text); color: var(--color-surface);
  font-weight: var(--weight-semibold); font-size: var(--text-sm);
}
.brand-text { display: flex; flex-direction: column; min-width: 0; }
.brand-name { font-weight: var(--weight-semibold); font-size: var(--text-base); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.brand-subtitle { font-size: var(--text-xs); color: var(--color-text-muted); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

.sidebar-nav { flex: 1; overflow-y: auto; padding: var(--space-3); }
.nav-group + .nav-group { margin-top: var(--space-5); }
.nav-group-label {
  padding: 0 var(--space-3) var(--space-2);
  font-size: var(--text-xs); font-weight: var(--weight-medium);
  text-transform: uppercase; letter-spacing: 0.05em; color: var(--color-text-subtle);
}
.nav-item {
  display: flex; align-items: center; gap: var(--space-3);
  height: 36px; padding: 0 var(--space-3);
  border-radius: var(--radius-md);
  color: var(--color-text-muted);
  font-weight: var(--weight-medium);
  text-decoration: none;
  transition: background var(--duration) var(--ease), color var(--duration) var(--ease);
}
.nav-item + .nav-item { margin-top: 2px; }
.nav-item:hover { background: var(--color-surface-muted); color: var(--color-text); }
.nav-item.is-active { background: var(--color-accent-soft); color: var(--color-accent-text); }
.nav-icon { width: 20px; height: 20px; flex-shrink: 0; }
.nav-label { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }

.sidebar-footer {
  display: flex; flex-direction: column; gap: var(--space-2);
  padding: var(--space-3);
  border-top: 1px solid var(--color-border);
}
.collapse-toggle {
  display: grid; place-items: center;
  height: 32px; border: 0; border-radius: var(--radius-md);
  background: transparent; color: var(--color-text-muted); cursor: pointer;
}
.collapse-toggle:hover { background: var(--color-surface-muted); color: var(--color-text); }
.collapse-toggle svg { width: 18px; height: 18px; }

.is-collapsed .sidebar-brand { justify-content: center; padding: 0; }
.is-collapsed .nav-item { justify-content: center; padding: 0; }

/* Mobile: off-canvas drawer */
@media (max-width: 1023px) {
  .sidebar {
    position: fixed; left: 0; top: 0; bottom: 0;
    width: var(--sidebar-width);
    transform: translateX(-100%);
    transition: transform 200ms var(--ease);
    z-index: var(--z-drawer);
    box-shadow: var(--shadow-lg);
  }
  .sidebar.is-open { transform: translateX(0); }
  .collapse-toggle { display: none; }
  /* Hide the whole footer if the toggle was its only content, or an empty bordered strip remains */
  .sidebar-footer:not(:has(> :not(.collapse-toggle))) { display: none; }
}
</style>
```

On mobile the drawer always shows full labels. The parent passes `collapsed = false` when `isMobile` is true (see below).

## Shell wiring in App.vue

```vue
<template>
  <div class="app-shell" :class="{ 'is-collapsed': effectiveCollapsed }">
    <AppSidebar
      :items="navItems"
      :brand-name="t('nav.companyName')"
      :brand-subtitle="t('nav.subtitle')"
      :collapsed="effectiveCollapsed"
      :mobile-open="mobileOpen"
      :is-mobile="isMobile"
      @toggle-collapse="toggleCollapse"
    >
      <template #footer><!-- e.g. <ProfileMenu ... /> --></template>
    </AppSidebar>
    <div v-if="isMobile && mobileOpen" class="sidebar-backdrop" @click="mobileOpen = false" />

    <div class="app-main">
      <header class="topbar">
        <button v-if="isMobile" class="icon-button" type="button" aria-label="Open navigation"
                :aria-expanded="mobileOpen" @click="mobileOpen = true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" aria-hidden="true">
            <path d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>
        <!-- Breadcrumb, not a heading: the view's own h2 is the page title -->
        <nav class="topbar-breadcrumb" aria-label="Breadcrumb">
          <span class="crumb-root">{{ t('nav.companyName') }}</span>
          <span class="crumb-sep" aria-hidden="true">/</span>
          <span class="crumb-current" aria-current="page">{{ currentTitle }}</span>
        </nav>
        <div class="topbar-actions"><!-- LanguageSwitcher, notifications, ProfileMenu --></div>
      </header>

      <!-- Global filter bar, if the app has one -->
      <main class="app-content">
        <router-view />
      </main>
    </div>
  </div>
</template>
```

```js
// inside setup()
const route = useRoute()
const navItems = computed(() => [
  { to: '/', label: t('nav.overview'), icon: 'dashboard' },
  { to: '/inventory', label: t('nav.inventory'), icon: 'inventory' },
  // ...
])
const currentTitle = computed(() =>
  navItems.value.find(i => i.to === '/' ? route.path === '/' : route.path.startsWith(i.to))?.label ?? ''
)

const STORAGE_KEY = 'sidebar-collapsed'
const readCollapsed = () => { try { return localStorage.getItem(STORAGE_KEY) === '1' } catch { return false } }
const collapsed = ref(readCollapsed())
const toggleCollapse = () => {
  collapsed.value = !collapsed.value
  try { localStorage.setItem(STORAGE_KEY, collapsed.value ? '1' : '0') } catch { /* storage unavailable */ }
}

const mq = window.matchMedia('(max-width: 1023px)')
const isMobile = ref(mq.matches)
const onMq = (e) => { isMobile.value = e.matches; if (!e.matches) mobileOpen.value = false }
const mobileOpen = ref(false)
const effectiveCollapsed = computed(() => !isMobile.value && collapsed.value)

const onKey = (e) => { if (e.key === 'Escape') mobileOpen.value = false }
watch(() => route.fullPath, () => { mobileOpen.value = false })
onMounted(() => { mq.addEventListener('change', onMq); window.addEventListener('keydown', onKey) })
onUnmounted(() => { mq.removeEventListener('change', onMq); window.removeEventListener('keydown', onKey) })
```

```css
/* global (unscoped) */
.app-shell {
  display: grid;
  grid-template-columns: var(--sidebar-width) minmax(0, 1fr);
  min-height: 100vh;
  transition: grid-template-columns 200ms var(--ease);
}
.app-shell.is-collapsed { grid-template-columns: var(--sidebar-width-collapsed) minmax(0, 1fr); }
.app-main { min-width: 0; display: flex; flex-direction: column; }
.topbar {
  position: sticky; top: 0; z-index: var(--z-topbar);
  display: flex; align-items: center; gap: var(--space-3);
  height: var(--topbar-height);
  padding: 0 var(--content-padding);
  background: color-mix(in srgb, var(--color-surface) 85%, transparent);
  backdrop-filter: saturate(180%) blur(8px);
  border-bottom: 1px solid var(--color-border);
}
.topbar-breadcrumb { display: flex; align-items: center; gap: var(--space-2); min-width: 0; font-size: var(--text-base); }
.crumb-root { color: var(--color-text-muted); white-space: nowrap; }
.crumb-sep { color: var(--color-text-subtle); }
.crumb-current { font-weight: var(--weight-medium); color: var(--color-text); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
@media (max-width: 640px) { .crumb-root, .crumb-sep { display: none; } }
.topbar-actions { margin-left: auto; display: flex; align-items: center; gap: var(--space-2); }
.icon-button {
  display: grid; place-items: center; width: 36px; height: 36px;
  border: 0; border-radius: var(--radius-md); background: transparent;
  color: var(--color-text-muted); cursor: pointer;
}
.icon-button:hover { background: var(--color-surface-muted); color: var(--color-text); }
.icon-button svg { width: 20px; height: 20px; }
.app-content {
  width: 100%; max-width: var(--content-max-width);
  margin: 0 auto; padding: var(--space-6) var(--content-padding) var(--space-12);
  box-sizing: border-box;
}
.sidebar-backdrop { position: fixed; inset: 0; background: rgba(15, 23, 42, 0.4); z-index: var(--z-backdrop); }

@media (max-width: 1023px) {
  .app-shell, .app-shell.is-collapsed { grid-template-columns: minmax(0, 1fr); }
}
```

If a global filter bar used to be sticky under the old header, set its `top` to `var(--topbar-height)` so it stacks under the new top bar, and make it `position: static` below 768px.
