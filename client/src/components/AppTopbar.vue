<template>
  <header class="topbar">
    <button
      v-if="isMobile"
      class="icon-button"
      type="button"
      aria-label="Open navigation"
      aria-controls="app-sidebar"
      :aria-expanded="mobileOpen"
      @click="$emit('open-nav')"
    >
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.75" stroke-linecap="round" aria-hidden="true">
        <path d="M4 6h16M4 12h16M4 18h16" />
      </svg>
    </button>
    <nav class="breadcrumb" aria-label="Breadcrumb">
      <span v-if="parent" class="breadcrumb-parent">{{ parent }}</span>
      <span v-if="parent" class="breadcrumb-sep" aria-hidden="true">/</span>
      <span class="breadcrumb-current" aria-current="page">{{ title }}</span>
    </nav>
    <div class="topbar-actions">
      <slot />
    </div>
  </header>
</template>

<script>
export default {
  name: 'AppTopbar',
  props: {
    title: { type: String, default: '' },
    parent: { type: String, default: '' },
    isMobile: { type: Boolean, default: false },
    mobileOpen: { type: Boolean, default: false }
  },
  emits: ['open-nav']
}
</script>

<style scoped>
.topbar {
  position: sticky;
  top: 0;
  z-index: calc(var(--z-sticky) + 1);
  display: flex;
  align-items: center;
  gap: var(--space-3);
  height: var(--topbar-height);
  padding: 0 var(--content-padding);
  background: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
}

.breadcrumb {
  display: flex;
  align-items: center;
  gap: var(--space-2);
  min-width: 0;
  font-size: var(--text-base);
  white-space: nowrap;
}

.breadcrumb-parent,
.breadcrumb-sep {
  color: var(--color-text-subtle);
}

.breadcrumb-parent {
  overflow: hidden;
  text-overflow: ellipsis;
}

.breadcrumb-current {
  font-weight: var(--weight-medium);
  color: var(--color-text);
  overflow: hidden;
  text-overflow: ellipsis;
}

.topbar-actions {
  margin-left: auto;
  display: flex;
  align-items: center;
  gap: var(--space-2);
}

.icon-button {
  display: grid;
  place-items: center;
  width: 36px;
  height: 36px;
  flex-shrink: 0;
  border: 0;
  border-radius: var(--radius-md);
  background: transparent;
  color: var(--color-text-muted);
  cursor: pointer;
}

.icon-button:hover {
  background: var(--color-surface-muted);
  color: var(--color-text);
}

.icon-button svg {
  width: 20px;
  height: 20px;
}

@media (max-width: 768px) {
  .breadcrumb-parent,
  .breadcrumb-sep { display: none; }
}

@media (max-width: 480px) {
  .topbar-actions { gap: var(--space-1); }
}
</style>
