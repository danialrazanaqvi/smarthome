<template>
  <div class="settings-container">
    <div class="management-setting">
      <h2>Management</h2>
      <div class="reset-reboot-btn">
        <button @click="resetprogram" class="control-btn primary">Reset Program</button>
        <button @click="rebootprocessor" class="control-btn primary">Reboot Processor</button>
      </div>
    </div>

    <div class="sat-switch-section">
      <h2>Satellite Settings</h2>
      <SAT :options="zoneList" v-model="selectedZones" />
    </div>

    <div class="zone-toggle-section">
      <h2>Zone Visibility</h2>
      <Zones :options="zones" v-model="activeZones" />
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import SAT from './SAT.vue'
import Zones from './Zones.vue'

interface Zone {
  id: string
  label: string
}

const zones: Zone[] = [
  { id: 'z1', label: 'Master Cabin' },
  { id: 'z2', label: 'MSalon+EXT' },
  { id: 'z3', label: 'Upper Salon' },
  { id: 'z4', label: 'Vip Port' },
  { id: 'z5', label: 'Guest Port' },
  { id: 'z6', label: 'Guest SDBT' },
  { id: 'z7', label: 'AFT MD' },
  { id: 'z8', label: 'AFT UD' },
  { id: 'z9', label: 'BOW' },
  { id: 'z10', label: 'Sundeck' },
  { id: 'z11', label: 'Beach' }
]

const activeZones = ref(['z1', 'z6'])

const zoneList: Zone[] = [
  { id: 'skyit', label: 'Sky IT' },
  { id: 'skyuk', label: 'SKY UK' },
  { id: 'skynz', label: 'SKY NZ' },
  { id: 'humax', label: 'HUMAX' },
  { id: 'nosat', label: 'NO SAT' }
]

const selectedZones = ref('skyit')

const resetprogram = () => {
  console.log('Program has been reset.')
}

const rebootprocessor = () => {
  console.log('Processor is rebooting...')
}
</script>

<style scoped>
.settings-container {
  width: 100%;
  padding: var(--spacing-md);
  display: grid;
  gap: var(--spacing-xl);
}

.management-setting,
.sat-switch-section,
.zone-toggle-section {
  background: var(--color-bg-secondary);
  border: 1px solid var(--color-border-primary);
  border-radius: var(--radius-md);
  padding: var(--spacing-lg);
}

.management-setting h2,
.sat-switch-section h2,
.zone-toggle-section h2 {
  color: var(--color-text-primary);
  margin-bottom: var(--spacing-lg);
  font-size: var(--font-size-lg);
  font-weight: var(--font-weight-semibold);
}

.reset-reboot-btn {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-md);
}

.control-btn {
  background: var(--color-bg-tertiary);
  color: var(--color-text-primary);
  border: 1px solid var(--color-border-primary);
  padding: var(--spacing-md) var(--spacing-lg);
  border-radius: var(--radius-md);
  cursor: pointer;
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-medium);
  transition: all var(--transition-base);
}

.control-btn:hover {
  background: var(--color-accent-primary);
  border-color: var(--color-accent-primary);
  color: var(--color-bg-primary);
}

.control-btn:active {
  transform: scale(0.98);
}

.control-btn.primary {
  background: var(--color-accent-primary);
  color: var(--color-bg-primary);
  border-color: var(--color-accent-primary);
}

.control-btn.primary:hover {
  background: var(--color-accent-primary);
  opacity: 0.9;
}

/* Responsive */
@media (max-width: 768px) {
  .reset-reboot-btn {
    grid-template-columns: 1fr;
  }

  .settings-container {
    padding: var(--spacing-sm);
    gap: var(--spacing-lg);
  }
}

@media (max-width: 480px) {
  .management-setting,
  .sat-switch-section,
  .zone-toggle-section {
    padding: var(--spacing-md);
  }
}
</style>
