<template>
  <aside
    id="app-sidebar"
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
      <router-link
        v-for="item in items"
        :key="item.to"
        :to="item.to"
        class="nav-item"
        active-class=""
        exact-active-class=""
        :class="{ 'is-active': isActive(item) }"
        :title="collapsed ? item.label : undefined"
        :aria-label="collapsed ? item.label : undefined"
      >
        <svg
          class="nav-icon"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="1.75"
          stroke-linecap="round"
          stroke-linejoin="round"
          aria-hidden="true"
        >
          <path v-for="d in icons[item.icon]" :key="d" :d="d" />
        </svg>
        <span v-if="!collapsed" class="nav-label">{{ item.label }}</span>
      </router-link>
    </nav>

    <div class="sidebar-footer">
      <button
        class="collapse-toggle"
        type="button"
        :aria-expanded="!collapsed"
        :aria-label="collapsed ? 'Expand sidebar' : 'Collapse sidebar'"
        :title="collapsed ? 'Expand sidebar' : 'Collapse sidebar'"
        @click="$emit('toggle-collapse')"
      >
        <svg
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="1.75"
          stroke-linecap="round"
          stroke-linejoin="round"
          aria-hidden="true"
        >
          <path :d="collapsed ? 'M9 18l6-6-6-6' : 'M15 18l-6-6 6-6'" />
        </svg>
      </button>
    </div>
  </aside>
</template>

<script>
import { computed } from 'vue'
import { useRoute } from 'vue-router'

export default {
  name: 'AppSidebar',
  props: {
    // [{ to, label, icon }]
    items: { type: Array, required: true },
    brandName: { type: String, required: true },
    brandSubtitle: { type: String, default: '' },
    collapsed: { type: Boolean, default: false },
    mobileOpen: { type: Boolean, default: false },
    isMobile: { type: Boolean, default: false }
  },
  emits: ['toggle-collapse'],
  setup(props) {
    const route = useRoute()
    const brandInitial = computed(() => props.brandName.trim().charAt(0).toUpperCase())

    // '/' must match exactly, otherwise it is a prefix of every route
    const isActive = (item) =>
      item.to === '/'
        ? route.path === '/'
        : route.path === item.to || route.path.startsWith(item.to + '/')

    // Stroke icons on a 24x24 grid, each entry is a list of path data
    const icons = {
      dashboard: ['M3 3h7v9H3z', 'M14 3h7v5h-7z', 'M14 12h7v9h-7z', 'M3 16h7v5H3z'],
      inventory: ['M21 8l-9-5-9 5 9 5 9-5z', 'M3 8v8l9 5 9-5V8', 'M12 13v8'],
      orders: ['M9 4h6a1 1 0 0 1 1 1v1H8V5a1 1 0 0 1 1-1z', 'M8 5H6a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2h-2', 'M8 11h8', 'M8 15h5'],
      finance: ['M3 7a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v10a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z', 'M3 10h18', 'M16 15h2'],
      trend: ['M3 17l6-6 4 4 8-8', 'M14 7h7v7'],
      reports: ['M4 20V10', 'M10 20V4', 'M16 20v-7', 'M2 20h20']
    }

    return { brandInitial, isActive, icons }
  }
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
  overflow: hidden;
  z-index: var(--z-sidebar);
}

.sidebar-brand {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  height: var(--topbar-height);
  padding: 0 var(--space-4);
  flex-shrink: 0;
}

.brand-mark {
  width: 32px;
  height: 32px;
  flex-shrink: 0;
  display: grid;
  place-items: center;
  border-radius: var(--radius-md);
  background: var(--color-sidebar-brand);
  color: #ffffff;
  font-weight: var(--weight-semibold);
  font-size: var(--text-sm);
}

.brand-text {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.brand-name {
  font-weight: var(--weight-semibold);
  font-size: var(--text-base);
  color: #ffffff;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.brand-subtitle {
  font-size: var(--text-xs);
  color: var(--color-sidebar-text);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar-nav {
  flex: 1;
  overflow-y: auto;
  padding: var(--space-3);
  display: flex;
  flex-direction: column;
  gap: var(--space-1);
}

.nav-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  height: 40px;
  padding: 0 var(--space-3);
  border-radius: var(--radius-md);
  color: var(--color-sidebar-text);
  font-weight: var(--weight-medium);
  text-decoration: none;
  transition: background var(--duration) var(--ease), color var(--duration) var(--ease);
}

.nav-item:hover {
  background: var(--color-sidebar-hover);
  color: var(--color-sidebar-text-strong);
}

.nav-item.is-active {
  background: var(--color-sidebar-active);
  color: var(--color-sidebar-active-text);
}

.nav-item:focus-visible,
.collapse-toggle:focus-visible {
  outline: 2px solid #a5b4fc;
  outline-offset: -2px;
}

.nav-icon {
  width: 20px;
  height: 20px;
  flex-shrink: 0;
}

.nav-label {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar-footer {
  padding: var(--space-3);
}

.collapse-toggle {
  display: grid;
  place-items: center;
  width: 100%;
  height: 32px;
  border: 0;
  border-radius: var(--radius-md);
  background: transparent;
  color: var(--color-sidebar-text);
  cursor: pointer;
  transition: background var(--duration) var(--ease), color var(--duration) var(--ease);
}

.collapse-toggle:hover {
  background: var(--color-sidebar-hover);
  color: var(--color-sidebar-text-strong);
}

.collapse-toggle svg {
  width: 18px;
  height: 18px;
}

.is-collapsed .sidebar-brand {
  justify-content: center;
  padding: 0;
}

.is-collapsed .nav-item {
  justify-content: center;
  padding: 0;
}

/* Mobile: off-canvas drawer */
@media (max-width: 1023px) {
  .sidebar {
    position: fixed;
    left: 0;
    top: 0;
    bottom: 0;
    width: var(--sidebar-width);
    transform: translateX(-100%);
    visibility: hidden;
    transition: transform 200ms var(--ease), visibility 200ms;
    z-index: var(--z-drawer);
    box-shadow: var(--shadow-lg);
  }

  .sidebar.is-open {
    transform: translateX(0);
    visibility: visible;
  }

  .sidebar-footer {
    display: none;
  }
}
</style>
