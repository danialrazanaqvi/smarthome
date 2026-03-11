<template>
  <div class="dashboard">
    <main class="dashboard-main">
      <transition name="fade" mode="out-in">
        <section v-if="activeTab === 'home'" class="section" key="home">
          <div class="widgets-grid">
            <Home />
          </div>
        </section>
        <section v-else-if="activeTab === 'av'" class="section" key="av">
          <div class="widgets-grid">
            <AV />
          </div>
        </section>
        <section v-else-if="activeTab === 'lightac'" class="section" key="lightac">
          <div class="widgets-grid">
            <LightAC />
          </div>
        </section>
        <section v-else-if="activeTab === 'setting'" class="section" key="setting">
          <div class="widgets-grid">
            <Setting />
          </div>
        </section>
      </transition>
    </main>
    <footer>
      <nav class="nav-tabs">
        <button
          v-for="tab in tabs"
          :key="tab.id"
          @click="activeTab = tab.id"
          @touchstart="activeTab = tab.id"
          :class="['nav-tab', { active: activeTab === tab.id }]"
        >
          {{ tab.name }}
        </button>
      </nav>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import Home from './Home.vue'
import AV from './AV.vue'
import Setting from './Setting.vue'
import LightAC from './LightAC.vue'

const activeTab = ref('home')

interface Tab {
  id: string
  name: string
}

const tabs = ref<Tab[]>([
  { id: 'home', name: 'Home' },
  { id: 'av', name: 'AV' },
  { id: 'lightac', name: 'LightAC' },
  { id: 'setting', name: 'Setting' },
])
</script>

<style scoped>
.dashboard {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--color-bg-primary);
  color: var(--color-text-primary);
}

.dashboard-main {
  flex: 1;
  padding: var(--spacing-lg) 1rem 80px;
  width: 100%;
}

.section {
  width: 100%;
}

.section h2 {
  margin-bottom: var(--spacing-md);
  font-size: var(--font-size-lg);
  font-weight: var(--font-weight-semibold);
}

.widgets-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: var(--spacing-md);
}

footer {
  position: fixed;
  bottom: 0;
  left: 0;
  width: 100%;
  background: var(--color-bg-secondary);
  border-top: 1px solid var(--color-border-primary);
  z-index: 10;
}

.nav-tabs {
  display: flex;
  height: 60px;
  width: 100%;
}

.nav-tab {
  flex: 1;
  background: transparent;
  color: var(--color-text-secondary);
  font-size: var(--font-size-sm);
  cursor: pointer;
  transition: all var(--transition-base);
  border: none;
  font-weight: var(--font-weight-medium);
}

.nav-tab:hover {
  color: var(--color-text-primary);
  background: var(--color-bg-active);
}

.nav-tab.active {
  color: var(--color-text-primary);
  border-top: 2px solid var(--color-accent-primary);
}

/* Tablet */
@media (min-width: 640px) {
  .dashboard-main {
    padding: var(--spacing-xl) 1.5rem 90px;
  }

  .widgets-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* Desktop */
@media (min-width: 1024px) {
  .dashboard-main {
    padding: var(--spacing-xl) 2rem 90px;
  }

  .widgets-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

/* Fade transition */
.fade-enter-active,
.fade-leave-active {
  transition: opacity var(--transition-base);
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}
</style>