<script setup lang="ts">
interface Option {
  id: string | number
  label: string
}

defineProps<{
  options: Option[]
  modelValue: string | number
}>()

const emit = defineEmits(['update:modelValue'])

const selectOption = (id: string | number) => {
  emit('update:modelValue', id)
}
</script>

<template>
  <div class="radio-group">
    <div
      v-for="item in options"
      :key="item.id"
      class="radio-item"
      :class="{ active: modelValue === item.id }"
      @click="selectOption(item.id)"
    >
      <div class="radio-circle">
        <div class="inner-dot" v-if="modelValue === item.id"></div>
      </div>
      <label>{{ item.label }}</label>
    </div>
  </div>
</template>

<style scoped>
.radio-group {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
  width: 100%;
}

.radio-item {
  display: flex;
  align-items: center;
  padding: var(--spacing-md);
  background: var(--color-bg-tertiary);
  border: 1px solid var(--color-border-primary);
  border-radius: var(--radius-md);
  cursor: pointer;
  transition: all var(--transition-base);
}

.radio-item:hover {
  background: var(--color-bg-active);
  border-color: var(--color-border-secondary);
}

.radio-item.active {
  border-color: var(--color-accent-primary);
  background: rgba(0, 150, 255, 0.1);
}

.radio-circle {
  width: 20px;
  height: 20px;
  border: 2px solid var(--color-border-secondary);
  border-radius: 50%;
  margin-right: var(--spacing-lg);
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.active .radio-circle {
  border-color: var(--color-accent-primary);
}

.inner-dot {
  width: 10px;
  height: 10px;
  background-color: var(--color-accent-primary);
  border-radius: 50%;
  box-shadow: 0 0 8px var(--color-accent-primary);
}

label {
  cursor: pointer;
  font-weight: var(--font-weight-medium);
  color: var(--color-text-primary);
  font-size: var(--font-size-sm);
}

/* Responsive */
@media (max-width: 480px) {
  .radio-item {
    padding: var(--spacing-sm) var(--spacing-md);
  }

  label {
    font-size: var(--font-size-xs);
  }
}
</style>