<script setup lang="ts">
interface AC {
  id: number
  name: string
  temp: number
}

const props = defineProps<{
  units: AC[]
}>()

const emit = defineEmits<{
  (e: 'update-temp', id: number, newTemp: number): void
}>()

const adjustTemp = (id: number, currentTemp: number, delta: number) => {
  const nextTemp = currentTemp + delta
  if (nextTemp >= 16 && nextTemp <= 30) {
    emit('update-temp', id, nextTemp)
  }
}
</script>

<template>
  <section class="ac-section">
    <div class="ac-grid">
      <div v-for="ac in units" :key="ac.id" class="ac-card">
        <div class="ac-header">
          <span class="ac-name">{{ ac.name }}</span>
          <span class="ac-icon">❄️</span>
        </div>

        <div class="temp-display">
          <span class="temp-value">{{ ac.temp }}°</span>
          <span class="temp-unit">Celsius</span>
        </div>

        <div class="temp-controls">
          <button
            @click="adjustTemp(ac.id, ac.temp, -1)"
            class="control-btn minus"
            :disabled="ac.temp <= 16"
          >
            −
          </button>
          <div class="divider"></div>
          <button
            @click="adjustTemp(ac.id, ac.temp, 1)"
            class="control-btn plus"
            :disabled="ac.temp >= 30"
          >
            +
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.ac-section {
  padding: 0;
  width: 100%;
}

.ac-grid {
  display: grid;
  gap: var(--spacing-md);
  grid-template-columns: 1fr;
}

@media (min-width: 640px) {
  .ac-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .ac-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.ac-card {
  background: var(--color-bg-secondary);
  border: 1px solid var(--color-border-primary);
  padding: var(--spacing-lg);
  border-radius: var(--radius-md);
  display: flex;
  flex-direction: column;
  align-items: center;
  transition: all var(--transition-base);
}

.ac-card:hover {
  border-color: var(--color-border-secondary);
  background: var(--color-bg-active);
}

.ac-header {
  width: 100%;
  display: flex;
  justify-content: space-between;
  margin-bottom: var(--spacing-md);
  align-items: center;
}

.ac-name {
  font-weight: var(--font-weight-medium);
  color: var(--color-text-secondary);
  font-size: var(--font-size-sm);
}

.ac-icon {
  font-size: var(--font-size-lg);
}

.temp-display {
  margin: var(--spacing-md) 0;
  text-align: center;
  width: 100%;
}

.temp-value {
  font-size: var(--font-size-3xl);
  font-weight: var(--font-weight-normal);
  color: var(--color-text-primary);
  display: block;
  line-height: 1;
}

.temp-unit {
  font-size: var(--font-size-xs);
  color: var(--color-accent-primary);
  text-transform: uppercase;
  letter-spacing: 2px;
  display: block;
  margin-top: var(--spacing-sm);
}

.temp-controls {
  display: flex;
  background: var(--color-bg-tertiary);
  border-radius: var(--radius-md);
  width: 100%;
  overflow: hidden;
  border: 1px solid var(--color-border-primary);
}

.control-btn {
  flex: 1;
  background: none;
  border: none;
  color: white;
  font-size: var(--font-size-lg);
  padding: var(--spacing-md);
  cursor: pointer;
  transition: all var(--transition-base);
  font-weight: var(--font-weight-semibold);
}

.control-btn:hover:not(:disabled) {
  background: var(--color-bg-active);
}

.control-btn:disabled {
  opacity: 0.3;
  cursor: not-allowed;
}

.divider {
  width: 1px;
  background: var(--color-border-primary);
}

.plus {
  color: var(--color-accent-warm);
}

.minus {
  color: var(--color-accent-cool);
}
</style>