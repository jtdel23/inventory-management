<script setup>
import { ref, watch } from 'vue'
import { useRoute } from 'vue-router'
import { useAuth } from '../composables/useAuth'
import { useI18n } from '../composables/useI18n'

const emit = defineEmits(['show-profile-details', 'show-tasks'])

const route = useRoute()
const { currentUser, logout, getInitials } = useAuth()
const { t, currentLocale, setLocale, availableLocales } = useI18n()

const isCollapsed = ref(localStorage.getItem('sidebar-collapsed') === 'true')
const mobileOpen = ref(false)

watch(isCollapsed, val => {
  localStorage.setItem('sidebar-collapsed', String(val))
})

const toggleCollapse = () => {
  isCollapsed.value = !isCollapsed.value
}

const navItems = [
  {
    path: '/',
    labelKey: 'nav.overview',
    fallbackLabel: 'Overview',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/></svg>`
  },
  {
    path: '/inventory',
    labelKey: 'nav.inventory',
    fallbackLabel: 'Inventory',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73l7 4a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16z"/></svg>`
  },
  {
    path: '/orders',
    labelKey: 'nav.orders',
    fallbackLabel: 'Orders',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M9 5H7a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2h-2"/><rect x="9" y="3" width="6" height="4" rx="2"/><line x1="9" y1="12" x2="15" y2="12"/><line x1="9" y1="16" x2="13" y2="16"/></svg>`
  },
  {
    path: '/spending',
    labelKey: 'nav.finance',
    fallbackLabel: 'Finance',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="1" x2="12" y2="23"/><path d="M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg>`
  },
  {
    path: '/demand',
    labelKey: 'nav.demandForecast',
    fallbackLabel: 'Demand Forecast',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polyline points="23 6 13.5 15.5 8.5 10.5 1 18"/><polyline points="17 6 23 6 23 12"/></svg>`
  },
  {
    path: '/reports',
    labelKey: null,
    fallbackLabel: 'Reports',
    icon: `<svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="18" y1="20" x2="18" y2="10"/><line x1="12" y1="20" x2="12" y2="4"/><line x1="6" y1="20" x2="6" y2="14"/></svg>`
  }
]

const isActive = (path) => {
  if (path === '/') return route.path === '/'
  return route.path.startsWith(path)
}

const getLabel = (item) => {
  if (item.labelKey) {
    try { return t(item.labelKey) } catch { return item.fallbackLabel }
  }
  return item.fallbackLabel
}
</script>

<template>
  <aside class="sidebar" :class="{ collapsed: isCollapsed, 'mobile-open': mobileOpen }">
    <!-- Header -->
    <div class="sidebar-header">
      <div class="sidebar-brand" v-show="!isCollapsed">
        <span class="brand-name">{{ t('nav.companyName') }}</span>
        <span class="brand-subtitle">{{ t('nav.subtitle') }}</span>
      </div>
      <button
        class="collapse-btn"
        @click="toggleCollapse"
        :title="isCollapsed ? 'Expand sidebar' : 'Collapse sidebar'"
      >
        <svg
          width="18"
          height="18"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
          :style="{ transform: isCollapsed ? 'rotate(180deg)' : 'none', transition: 'transform 0.3s ease' }"
        >
          <path d="M15 18l-6-6 6-6"/>
        </svg>
      </button>
    </div>

    <!-- Nav label when expanded -->
    <div class="nav-section-label" v-show="!isCollapsed">NAVIGATION</div>

    <!-- Navigation -->
    <nav class="sidebar-nav">
      <router-link
        v-for="item in navItems"
        :key="item.path"
        :to="item.path"
        class="nav-item"
        :class="{ active: isActive(item.path) }"
        :title="isCollapsed ? getLabel(item) : ''"
      >
        <span class="nav-icon" v-html="item.icon"></span>
        <span class="nav-label" v-show="!isCollapsed">{{ getLabel(item) }}</span>
      </router-link>
    </nav>

    <!-- Spacer -->
    <div class="sidebar-spacer"></div>

    <!-- Language Switcher in sidebar footer area -->
    <div class="sidebar-lang" v-show="!isCollapsed">
      <div class="lang-label">LANGUAGE</div>
      <div class="lang-options">
        <button
          v-for="locale in availableLocales"
          :key="locale"
          class="lang-btn"
          :class="{ active: currentLocale === locale }"
          @click="setLocale(locale)"
        >
          {{ locale === 'en' ? 'EN' : 'JA' }}
        </button>
      </div>
    </div>

    <!-- Divider -->
    <div class="sidebar-divider"></div>

    <!-- User section -->
    <div class="sidebar-footer">
      <div class="sidebar-user">
        <div class="user-avatar">{{ getInitials(currentUser.name) }}</div>
        <div class="user-info" v-show="!isCollapsed">
          <span class="user-name">{{ currentUser.name }}</span>
          <span class="user-role">{{ currentUser.jobTitle }}</span>
        </div>
      </div>

      <div class="footer-actions" v-show="!isCollapsed">
        <button class="footer-btn" @click="emit('show-profile-details')" title="Profile">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/>
            <circle cx="12" cy="7" r="4"/>
          </svg>
        </button>
        <button class="footer-btn" @click="emit('show-tasks')" title="Tasks">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M9 5H7a2 2 0 0 0-2 2v12a2 2 0 0 0 2 2h10a2 2 0 0 0 2-2V7a2 2 0 0 0-2-2h-2"/>
            <rect x="9" y="3" width="6" height="4" rx="2"/>
            <polyline points="9 12 11 14 15 10"/>
          </svg>
        </button>
        <button class="footer-btn logout-btn" @click="logout" title="Logout">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/>
            <polyline points="16 17 21 12 16 7"/>
            <line x1="21" y1="12" x2="9" y2="12"/>
          </svg>
        </button>
      </div>
    </div>
  </aside>
  <div class="sidebar-backdrop" v-if="mobileOpen" @click="mobileOpen = false"></div>
</template>

<style scoped>
.sidebar {
  width: var(--sidebar-width);
  min-width: var(--sidebar-width);
  background: var(--color-bg-sidebar);
  display: flex;
  flex-direction: column;
  height: 100vh;
  position: sticky;
  top: 0;
  overflow: hidden;
  transition: width var(--transition-slow), min-width var(--transition-slow);
  box-shadow: var(--shadow-sidebar);
  z-index: 200;
  flex-shrink: 0;
}

.sidebar.collapsed {
  width: var(--sidebar-width-collapsed);
  min-width: var(--sidebar-width-collapsed);
}

/* Header */
.sidebar-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1.25rem 1rem;
  border-bottom: 1px solid var(--color-border-sidebar);
  min-height: 64px;
  flex-shrink: 0;
}

.sidebar-brand {
  display: flex;
  flex-direction: column;
  gap: 0.125rem;
  overflow: hidden;
  min-width: 0;
}

.brand-name {
  font-size: 0.875rem;
  font-weight: var(--font-weight-bold);
  color: var(--color-text-sidebar-active);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.brand-subtitle {
  font-size: 0.688rem;
  color: var(--color-text-sidebar);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.collapse-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 28px;
  height: 28px;
  background: transparent;
  border: 1px solid var(--color-border-sidebar);
  border-radius: var(--radius-md);
  color: var(--color-text-sidebar);
  cursor: pointer;
  transition: all var(--transition-fast);
  flex-shrink: 0;
}

.collapse-btn:hover {
  background: var(--color-bg-sidebar-hover);
  color: var(--color-text-sidebar-active);
}

.sidebar.collapsed .sidebar-header {
  justify-content: center;
}

/* Nav section label */
.nav-section-label {
  padding: 1rem 1rem 0.375rem;
  font-size: 0.625rem;
  font-weight: var(--font-weight-bold);
  color: var(--color-text-sidebar);
  opacity: 0.5;
  letter-spacing: 0.1em;
  flex-shrink: 0;
}

/* Navigation */
.sidebar-nav {
  display: flex;
  flex-direction: column;
  padding: 0.25rem 0.5rem;
  gap: 2px;
  flex-shrink: 0;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: var(--space-3);
  padding: 0.625rem 0.75rem;
  border-radius: var(--radius-md);
  color: var(--color-text-sidebar);
  text-decoration: none;
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-medium);
  transition: all var(--transition-fast);
  white-space: nowrap;
  overflow: hidden;
  border-left: 3px solid transparent;
  margin-left: 0;
}

.nav-item:hover {
  background: var(--color-bg-sidebar-hover);
  color: var(--color-text-sidebar-active);
  border-left-color: rgba(148, 163, 184, 0.4);
}

.nav-item.active {
  background: var(--color-bg-sidebar-active);
  color: var(--color-text-sidebar-active);
  border-left-color: var(--color-brand);
}

.nav-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
  width: 18px;
  height: 18px;
}

.nav-label {
  overflow: hidden;
  text-overflow: ellipsis;
}

.sidebar.collapsed .nav-item {
  justify-content: center;
  padding: 0.625rem;
  border-left-color: transparent;
}

.sidebar.collapsed .nav-item.active {
  border-left-color: transparent;
  background: var(--color-bg-sidebar-active);
}

/* Spacer */
.sidebar-spacer {
  flex: 1;
}

/* Language switcher */
.sidebar-lang {
  padding: 0.75rem 1rem;
  border-top: 1px solid var(--color-border-sidebar);
  flex-shrink: 0;
}

.lang-label {
  font-size: 0.625rem;
  font-weight: var(--font-weight-bold);
  color: var(--color-text-sidebar);
  opacity: 0.5;
  letter-spacing: 0.1em;
  margin-bottom: 0.5rem;
}

.lang-options {
  display: flex;
  gap: 0.375rem;
}

.lang-btn {
  padding: 0.25rem 0.625rem;
  background: transparent;
  border: 1px solid var(--color-border-sidebar);
  border-radius: var(--radius-sm);
  color: var(--color-text-sidebar);
  font-size: 0.75rem;
  font-weight: var(--font-weight-semibold);
  cursor: pointer;
  transition: all var(--transition-fast);
  font-family: inherit;
}

.lang-btn:hover {
  background: var(--color-bg-sidebar-hover);
  color: var(--color-text-sidebar-active);
}

.lang-btn.active {
  background: var(--color-brand);
  border-color: var(--color-brand);
  color: white;
}

/* Divider */
.sidebar-divider {
  height: 1px;
  background: var(--color-border-sidebar);
  margin: 0;
  flex-shrink: 0;
}

/* Footer */
.sidebar-footer {
  padding: 0.75rem 0.75rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  flex-shrink: 0;
}

.sidebar-user {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  min-width: 0;
}

.user-avatar {
  width: 32px;
  height: 32px;
  border-radius: 50%;
  background: linear-gradient(135deg, #2563eb 0%, #1e40af 100%);
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: var(--font-weight-bold);
  font-size: 0.75rem;
  letter-spacing: 0.025em;
  flex-shrink: 0;
}

.user-info {
  display: flex;
  flex-direction: column;
  gap: 0.125rem;
  min-width: 0;
  overflow: hidden;
}

.user-name {
  font-size: 0.813rem;
  font-weight: var(--font-weight-semibold);
  color: var(--color-text-sidebar-active);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.user-role {
  font-size: 0.688rem;
  color: var(--color-text-sidebar);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.footer-actions {
  display: flex;
  gap: 0.375rem;
}

.footer-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 30px;
  height: 30px;
  background: transparent;
  border: 1px solid var(--color-border-sidebar);
  border-radius: var(--radius-md);
  color: var(--color-text-sidebar);
  cursor: pointer;
  transition: all var(--transition-fast);
}

.footer-btn:hover {
  background: var(--color-bg-sidebar-hover);
  color: var(--color-text-sidebar-active);
}

.logout-btn:hover {
  border-color: rgba(220, 38, 38, 0.5);
  color: #f87171;
  background: rgba(220, 38, 38, 0.1);
}

.sidebar.collapsed .sidebar-footer {
  align-items: center;
}

.sidebar.collapsed .sidebar-user {
  justify-content: center;
}

/* Backdrop for mobile */
.sidebar-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  z-index: 199;
}

/* Responsive */
@media (max-width: 1024px) {
  .sidebar:not(.mobile-open) {
    width: var(--sidebar-width-collapsed);
    min-width: var(--sidebar-width-collapsed);
  }
  .sidebar:not(.mobile-open) .nav-item {
    justify-content: center;
    padding: 0.625rem;
  }
}

@media (max-width: 768px) {
  .sidebar {
    position: fixed;
    left: -260px;
    transition: left var(--transition-slow);
    width: var(--sidebar-width) !important;
    min-width: var(--sidebar-width) !important;
  }
  .sidebar.mobile-open {
    left: 0;
  }
}
</style>
