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
    />
    <div v-if="isMobile && mobileOpen" class="sidebar-backdrop" @click="mobileOpen = false" />

    <div class="app-main">
      <AppTopbar
        :title="currentTitle"
        :parent="t('nav.companyName')"
        :is-mobile="isMobile"
        :mobile-open="mobileOpen"
        @open-nav="mobileOpen = true"
      >
        <LanguageSwitcher />
        <ProfileMenu
          @show-profile-details="showProfileDetails = true"
          @show-tasks="showTasks = true"
        />
      </AppTopbar>
      <FilterBar />
      <main class="app-content">
        <router-view />
      </main>
    </div>

    <ProfileDetailsModal
      :is-open="showProfileDetails"
      @close="showProfileDetails = false"
    />

    <TasksModal
      :is-open="showTasks"
      :tasks="tasks"
      @close="showTasks = false"
      @add-task="addTask"
      @delete-task="deleteTask"
      @toggle-task="toggleTask"
    />
  </div>
</template>

<script>
import { ref, onMounted, onUnmounted, computed, watch } from 'vue'
import { useRoute } from 'vue-router'
import { api } from './api'
import { useAuth } from './composables/useAuth'
import { useI18n } from './composables/useI18n'
import AppSidebar from './components/AppSidebar.vue'
import AppTopbar from './components/AppTopbar.vue'
import FilterBar from './components/FilterBar.vue'
import ProfileMenu from './components/ProfileMenu.vue'
import ProfileDetailsModal from './components/ProfileDetailsModal.vue'
import TasksModal from './components/TasksModal.vue'
import LanguageSwitcher from './components/LanguageSwitcher.vue'

export default {
  name: 'App',
  components: {
    AppSidebar,
    AppTopbar,
    FilterBar,
    ProfileMenu,
    ProfileDetailsModal,
    TasksModal,
    LanguageSwitcher
  },
  setup() {
    const { currentUser } = useAuth()
    const { t } = useI18n()
    const route = useRoute()
    const showProfileDetails = ref(false)
    const showTasks = ref(false)
    const apiTasks = ref([])

    // Merge mock tasks from currentUser with API tasks
    const tasks = computed(() => {
      return [...currentUser.value.tasks, ...apiTasks.value]
    })

    const loadTasks = async () => {
      try {
        apiTasks.value = await api.getTasks()
      } catch (err) {
        console.error('Failed to load tasks:', err)
      }
    }

    const addTask = async (taskData) => {
      try {
        const newTask = await api.createTask(taskData)
        // Add new task to the beginning of the array
        apiTasks.value.unshift(newTask)
      } catch (err) {
        console.error('Failed to add task:', err)
      }
    }

    const deleteTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const isMockTask = currentUser.value.tasks.some(t => t.id === taskId)

        if (isMockTask) {
          // Remove from mock tasks
          const index = currentUser.value.tasks.findIndex(t => t.id === taskId)
          if (index !== -1) {
            currentUser.value.tasks.splice(index, 1)
          }
        } else {
          // Remove from API tasks
          await api.deleteTask(taskId)
          apiTasks.value = apiTasks.value.filter(t => t.id !== taskId)
        }
      } catch (err) {
        console.error('Failed to delete task:', err)
      }
    }

    const toggleTask = async (taskId) => {
      try {
        // Check if it's a mock task (from currentUser)
        const mockTask = currentUser.value.tasks.find(t => t.id === taskId)

        if (mockTask) {
          // Toggle mock task status
          mockTask.status = mockTask.status === 'pending' ? 'completed' : 'pending'
        } else {
          // Toggle API task
          const updatedTask = await api.toggleTask(taskId)
          const index = apiTasks.value.findIndex(t => t.id === taskId)
          if (index !== -1) {
            apiTasks.value[index] = updatedTask
          }
        }
      } catch (err) {
        console.error('Failed to toggle task:', err)
      }
    }

    // Navigation: one entry per routed page
    const navItems = computed(() => [
      { to: '/', label: t('nav.overview'), icon: 'dashboard' },
      { to: '/inventory', label: t('nav.inventory'), icon: 'inventory' },
      { to: '/orders', label: t('nav.orders'), icon: 'orders' },
      { to: '/spending', label: t('nav.finance'), icon: 'finance' },
      { to: '/demand', label: t('nav.demandForecast'), icon: 'trend' },
      { to: '/reports', label: t('nav.reports'), icon: 'reports' }
    ])

    const currentTitle = computed(() => {
      const match = navItems.value.find(i => (i.to === '/' ? route.path === '/' : route.path === i.to))
      return match ? match.label : ''
    })

    // Sidebar collapse preference (desktop only)
    const STORAGE_KEY = 'sidebar-collapsed'
    const readCollapsed = () => {
      try { return localStorage.getItem(STORAGE_KEY) === '1' } catch (e) { return false }
    }
    const collapsed = ref(readCollapsed())
    const toggleCollapse = () => {
      collapsed.value = !collapsed.value
      try { localStorage.setItem(STORAGE_KEY, collapsed.value ? '1' : '0') } catch (e) { /* storage unavailable */ }
    }

    // Below 1024px the sidebar becomes an off-canvas drawer
    const mobileOpen = ref(false)
    const mq = window.matchMedia('(max-width: 1023px)')
    const isMobile = ref(mq.matches)
    const onMq = (e) => {
      isMobile.value = e.matches
      if (!e.matches) mobileOpen.value = false
    }
    const effectiveCollapsed = computed(() => !isMobile.value && collapsed.value)
    const onKey = (e) => {
      if (e.key === 'Escape') mobileOpen.value = false
    }
    watch(() => route.fullPath, () => { mobileOpen.value = false })

    onMounted(() => {
      loadTasks()
      mq.addEventListener('change', onMq)
      window.addEventListener('keydown', onKey)
    })
    onUnmounted(() => {
      mq.removeEventListener('change', onMq)
      window.removeEventListener('keydown', onKey)
    })

    return {
      t,
      navItems,
      currentTitle,
      effectiveCollapsed,
      toggleCollapse,
      mobileOpen,
      isMobile,
      showProfileDetails,
      showTasks,
      tasks,
      addTask,
      deleteTask,
      toggleTask
    }
  }
}
</script>

<style>
/* Design tokens: 4px spacing scale, slate neutrals, blue accent (derived from the original palette) */
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;

  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
  --text-xs: 12px;
  --text-sm: 13px;
  --text-base: 14px;
  --text-md: 16px;
  --text-lg: 18px;
  --text-xl: 22px;
  --text-2xl: 28px;
  --weight-regular: 400;
  --weight-medium: 500;
  --weight-semibold: 600;
  --leading-tight: 1.25;
  --leading-normal: 1.5;

  --color-bg: #f8fafc;
  --color-surface: #ffffff;
  --color-surface-muted: #f1f5f9;
  --color-sidebar: #0f172a;
  --color-sidebar-text: #94a3b8;
  --color-sidebar-text-strong: #f1f5f9;
  --color-sidebar-hover: #1e293b;
  --color-sidebar-active: rgba(99, 102, 241, 0.18);
  --color-sidebar-active-text: #e0e7ff;
  --color-sidebar-brand: #6366f1;
  --color-border: #e2e8f0;
  --color-border-strong: #cbd5e1;
  --color-text: #0f172a;
  --color-text-body: #334155;
  --color-text-muted: #64748b;
  --color-text-subtle: #94a3b8;

  --color-accent: #4f46e5;
  --color-accent-hover: #4338ca;
  --color-accent-soft: #eef2ff;
  --color-accent-text: #4338ca;
  --color-focus: rgba(79, 70, 229, 0.35);

  --color-success: #059669;  --color-success-soft: #d1fae5;  --color-success-text: #065f46;
  --color-warning: #ea580c;  --color-warning-soft: #fed7aa;  --color-warning-text: #92400e;
  --color-danger: #dc2626;   --color-danger-soft: #fecaca;   --color-danger-text: #991b1b;
  --color-info: #2563eb;     --color-info-soft: #dbeafe;     --color-info-text: #1e40af;

  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-full: 999px;
  --shadow-xs: 0 1px 2px rgba(15, 23, 42, 0.04);
  --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.06), 0 1px 2px rgba(15, 23, 42, 0.04);
  --shadow-md: 0 4px 12px rgba(15, 23, 42, 0.08);
  --shadow-lg: 0 10px 30px rgba(15, 23, 42, 0.12);

  --sidebar-width: 248px;
  --sidebar-width-collapsed: 68px;
  --topbar-height: 56px;
  --content-max-width: 1440px;
  --content-padding: var(--space-8);

  --z-sticky: 10;
  --z-sidebar: 40;
  --z-backdrop: 45;
  --z-drawer: 50;

  --ease: cubic-bezier(0.2, 0, 0, 1);
  --duration: 160ms;
}

@media (max-width: 768px) {
  :root { --content-padding: var(--space-4); }
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { transition-duration: 0ms !important; animation-duration: 0ms !important; }
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: var(--font-sans);
  font-size: var(--text-base);
  line-height: var(--leading-normal);
  background: var(--color-bg);
  color: var(--color-text-body);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

h1, h2, h3 { letter-spacing: -0.015em; line-height: var(--leading-tight); }
:focus-visible { outline: 2px solid var(--color-accent); outline-offset: 2px; }

/* App shell */
.app-shell {
  display: grid;
  grid-template-columns: var(--sidebar-width) minmax(0, 1fr);
  min-height: 100vh;
  transition: grid-template-columns 200ms var(--ease);
}

.app-shell.is-collapsed {
  grid-template-columns: var(--sidebar-width-collapsed) minmax(0, 1fr);
}

.app-main {
  min-width: 0;
  display: flex;
  flex-direction: column;
}

.app-content {
  flex: 1;
  width: 100%;
  max-width: var(--content-max-width);
  margin: 0 auto;
  padding: var(--space-6) var(--content-padding) var(--space-12);
}

.sidebar-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(15, 23, 42, 0.4);
  z-index: var(--z-backdrop);
}

@media (max-width: 1023px) {
  .app-shell,
  .app-shell.is-collapsed {
    grid-template-columns: minmax(0, 1fr);
  }
}

/* Page header */
.page-header {
  margin-bottom: var(--space-6);
}

.page-header h2 {
  font-size: var(--text-xl);
  font-weight: var(--weight-semibold);
  color: var(--color-text);
}

.page-header p {
  color: var(--color-text-muted);
  font-size: var(--text-base);
  margin-top: var(--space-1);
}

/* Stat tiles */
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(220px, 100%), 1fr));
  gap: var(--space-4);
  margin-bottom: var(--space-6);
}

.stat-card {
  background: var(--color-surface);
  padding: var(--space-6);
  border-radius: var(--radius-lg);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-xs);
  transition: border-color var(--duration) var(--ease), box-shadow var(--duration) var(--ease);
}

.stat-card:hover {
  border-color: var(--color-border-strong);
  box-shadow: var(--shadow-md);
}

.stat-label {
  color: var(--color-text-muted);
  font-size: var(--text-sm);
  font-weight: var(--weight-medium);
  margin-bottom: var(--space-2);
}

.stat-value {
  font-size: var(--text-2xl);
  font-weight: var(--weight-semibold);
  color: var(--color-text);
  font-variant-numeric: tabular-nums;
}

.stat-card.warning .stat-value { color: var(--color-warning); }
.stat-card.success .stat-value { color: var(--color-success); }
.stat-card.danger .stat-value { color: var(--color-danger); }
.stat-card.info .stat-value { color: var(--color-info); }

/* Cards */
.card {
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  padding: var(--space-6);
  border: 1px solid var(--color-border);
  box-shadow: var(--shadow-xs);
  margin-bottom: var(--space-6);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--space-4);
  margin-bottom: var(--space-4);
  padding-bottom: var(--space-4);
  border-bottom: 1px solid var(--color-border);
}

.card-title {
  font-size: var(--text-md);
  font-weight: var(--weight-semibold);
  color: var(--color-text);
}

/* Tables */
.table-container {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
}

thead {
  background: var(--color-bg);
  border-top: 1px solid var(--color-border);
  border-bottom: 1px solid var(--color-border);
}

th {
  text-align: left;
  padding: var(--space-3);
  font-weight: var(--weight-medium);
  color: var(--color-text-muted);
  font-size: var(--text-xs);
  text-transform: uppercase;
  letter-spacing: 0.04em;
  white-space: nowrap;
}

td {
  padding: var(--space-3);
  border-top: 1px solid var(--color-surface-muted);
  color: var(--color-text-body);
  font-size: var(--text-base);
  font-variant-numeric: tabular-nums;
}

tbody tr {
  transition: background-color var(--duration) var(--ease);
}

tbody tr:hover {
  background: var(--color-surface-muted);
}

/* Badges: color is reserved for meaning */
.badge {
  display: inline-flex;
  align-items: center;
  padding: 2px var(--space-2);
  border-radius: var(--radius-full);
  font-size: var(--text-xs);
  font-weight: var(--weight-medium);
  letter-spacing: 0.02em;
  white-space: nowrap;
}

.badge.success, .badge.increasing { background: var(--color-success-soft); color: var(--color-success-text); }
.badge.warning, .badge.medium { background: var(--color-warning-soft); color: var(--color-warning-text); }
.badge.danger, .badge.decreasing, .badge.high { background: var(--color-danger-soft); color: var(--color-danger-text); }
.badge.info, .badge.low { background: var(--color-info-soft); color: var(--color-info-text); }
.badge.stable { background: #e0e7ff; color: #3730a3; }

/* States */
.loading {
  text-align: center;
  padding: var(--space-12);
  color: var(--color-text-muted);
  font-size: var(--text-base);
}

.error {
  background: #fef2f2;
  border: 1px solid var(--color-danger-soft);
  color: var(--color-danger-text);
  padding: var(--space-4);
  border-radius: var(--radius-md);
  margin: var(--space-4) 0;
  font-size: var(--text-base);
}
</style>
