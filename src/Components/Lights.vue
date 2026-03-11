<script setup lang="ts">
interface Light {
  id: number
  name: string
  status: boolean
}

defineProps<{
  items: Light[]
}>()

const emit = defineEmits(['toggle-light'])

const handleToggle = (id: number) => {
  emit('toggle-light', id)
}
</script>

<template>
  <section class="lights-section">
    <div class="lights-grid">
      <div
        v-for="light in items"
        :key="light.id"
        class="light-card"
        :class="{ 'is-on': light.status }"
        @click="handleToggle(light.id)"
      >
        <div class="light-info">
          <span class="room-name">{{ light.name }}</span>
          <span class="status-label">{{ light.status ? 'Active' : 'Inactive' }}</span>
        </div>

        <div class="toggle-switch">
          <div class="toggle-handle"></div>
        </div>

        <div v-if="light.status" class="glow-effect"></div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.lights-section {
  padding: 0;
  width: 100%;
}

.lights-grid {
  display: grid;
  gap: var(--spacing-md);
  grid-template-columns: 1fr;
}

@media (min-width: 640px) {
  .lights-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .lights-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.light-card {
  position: relative;
  background: var(--color-bg-secondary);
  border: 1px solid var(--color-border-primary);
  padding: var(--spacing-lg);
  border-radius: var(--radius-md);
  display: flex;
  justify-content: space-between;
  align-items: center;
  cursor: pointer;
  transition: all var(--transition-base);
  overflow: hidden;
}

.light-card:hover {
  background: var(--color-bg-active);
  border-color: var(--color-border-secondary);
}

.light-card.is-on {
  border-color: var(--color-accent-secondary);
  background: rgba(255, 204, 0, 0.08);
}

.light-info {
  display: flex;
  flex-direction: column;
  z-index: 2;
  gap: var(--spacing-xs);
}

.room-name {
  font-size: var(--font-size-base);
  font-weight: var(--font-weight-medium);
  color: var(--color-text-primary);
}

.status-label {
  font-size: var(--font-size-xs);
  color: var(--color-text-tertiary);
}

.is-on .status-label {
  color: var(--color-accent-secondary);
}

.toggle-switch {
  width: 44px;
  height: 24px;
  background: var(--color-bg-tertiary);
  border-radius: 12px;
  position: relative;
  transition: background var(--transition-base);
  z-index: 2;
  border: 1px solid var(--color-border-primary);
}

.is-on .toggle-switch {
  background: var(--color-accent-secondary);
  border-color: var(--color-accent-secondary);
}

.toggle-handle {
  width: 18px;
  height: 18px;
  background: white;
  border-radius: 50%;
  position: absolute;
  top: 3px;
  left: 3px;
  transition: transform var(--transition-base);
}

.is-on .toggle-handle {
  transform: translateX(20px);
}

.glow-effect {
  position: absolute;
  top: 50%;
  left: 50%;
  width: 100%;
  height: 100%;
  background: radial-gradient(circle, rgba(255, 204, 0, 0.15) 0%, transparent 70%);
  transform: translate(-50%, -50%);
  z-index: 1;
}
</style>