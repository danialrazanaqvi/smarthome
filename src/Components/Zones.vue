<script setup lang="ts">
interface Option {
  id: string | number
  label: string
}

const props = defineProps<{
  options: Option[]
  modelValue: (string | number)[]
}>()

const emit = defineEmits(['update:modelValue'])

const toggleSwitch = (id: string | number) => {
  const newSelections = [...props.modelValue]
  const index = newSelections.indexOf(id)
  if (index === -1) {
    newSelections.push(id)
  } else {
    newSelections.splice(index, 1)
  }
  emit('update:modelValue', newSelections)
}
</script>

<template>
  <div class="toggle-grid">
    <div
      v-for="item in options"
      :key="item.id"
      class="toggle-card"
      :class="{ 'is-active': modelValue.includes(item.id) }"
      @click="toggleSwitch(item.id)"
    >
      <div class="card-info">
        <span class="toggle-label">{{ item.label }}</span>
        <span class="status-text">{{ modelValue.includes(item.id) ? 'ON' : 'OFF' }}</span>
      </div>

      <div class="switch" :class="{ 'is-on': modelValue.includes(item.id) }">
        <div class="handle"></div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.toggle-grid {
  display: grid;
  gap: var(--spacing-md);
  width: 100%;
  grid-template-columns: 1fr;
}

@media (min-width: 640px) {
  .toggle-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .toggle-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.toggle-card {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: var(--spacing-lg);
  background: var(--color-bg-tertiary);
  border: 1px solid var(--color-border-primary);
  border-radius: var(--radius-md);
  cursor: pointer;
  transition: all var(--transition-base);
}

.toggle-card:hover {
  background: var(--color-bg-active);
  border-color: var(--color-border-secondary);
}

.toggle-card.is-active {
  border-color: var(--color-accent-primary);
  background: rgba(0, 150, 255, 0.1);
}

.card-info {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xs);
}

.toggle-label {
  font-size: var(--font-size-base);
  font-weight: var(--font-weight-medium);
  color: var(--color-text-primary);
}

.status-text {
  font-size: var(--font-size-xs);
  color: var(--color-text-tertiary);
  font-weight: var(--font-weight-medium);
}

.is-active .status-text {
  color: var(--color-accent-primary);
}

.switch {
  width: 44px;
  height: 24px;
  background-color: var(--color-bg-secondary);
  border-radius: 100px;
  position: relative;
  transition: all var(--transition-base);
  border: 1px solid var(--color-border-primary);
  flex-shrink: 0;
}

.switch.is-on {
  background-color: var(--color-accent-primary);
  border-color: var(--color-accent-primary);
}

.handle {
  width: 18px;
  height: 18px;
  background: white;
  border-radius: 50%;
  position: absolute;
  top: 3px;
  left: 3px;
  transition: all var(--transition-base);
}

.is-on .handle {
  transform: translateX(20px);
}

/* Responsive */
@media (max-width: 480px) {
  .toggle-card {
    padding: var(--spacing-md);
  }

  .toggle-grid {
    grid-template-columns: 1fr;
  }
}
</style>