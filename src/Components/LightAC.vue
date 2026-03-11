<template>
  <div class="container">
    <header class="header">
      <h1>Lights & Climate Control</h1>
    </header>
    <div>
      <div class="section">
        <h2>Lighting</h2>
        <div class="devices-list">
          <Lights :items="lightsData" @toggle-light="toggleLightStatus" />
        </div>
      </div>

      <div class="section">
        <h2>Temperature Control</h2>
        <AirCondition :units="airConditioners" @update-temp="handleTempUpdate" />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import Lights from './Lights.vue'
import AirCondition from './AirCondition.vue'

interface Light {
  id: number
  name: string
  status: boolean
}

const lightsData = ref<Light[]>([
  { id: 1, name: 'Living Room', status: true },
  { id: 2, name: 'Bedroom', status: false },
  { id: 3, name: 'Kitchen', status: true },
  { id: 4, name: 'Bathroom', status: false }
])

const toggleLightStatus = (id: number) => {
  const light = lightsData.value.find(l => l.id === id)
  if (light) {
    light.status = !light.status
  }
}

interface AC {
  id: number
  name: string
  temp: number
}

const airConditioners = ref<AC[]>([
  { id: 1, name: 'Living Room', temp: 22 },
  { id: 2, name: 'Bedroom', temp: 20 },
  { id: 3, name: 'Kitchen', temp: 24 }
])

const handleTempUpdate = (id: number, newTemp: number) => {
  const ac = airConditioners.value.find(a => a.id === id)
  if (ac) {
    ac.temp = newTemp
  }
}
</script>

<style scoped>
.container {
  padding: var(--spacing-md);
  max-width: 1200px;
  margin: 0 auto;
  width: 100%;
}

.header {
  margin-bottom: var(--spacing-xl);
}

.header h1 {
  text-align: center;
  color: var(--color-text-primary);
  font-size: var(--font-size-2xl);
}

.section h2 {
  color: var(--color-text-primary);
  margin-bottom: var(--spacing-md);
  padding-bottom: var(--spacing-md);
  border-bottom: 2px solid var(--color-accent-primary);
  font-size: var(--font-size-lg);
  font-weight: var(--font-weight-semibold);
}

.devices-list {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: var(--spacing-md);
}

/* Tablet */
@media (max-width: 768px) {
    .container {
    padding: var(--spacing-md);
  }
}

/* Mobile */
@media (max-width: 480px) {
  .devices-list {
    grid-template-columns: 1fr;
  }

  .container {
    padding: var(--spacing-sm);
  }

  .header h1 {
    font-size: var(--font-size-xl);
  }
}
</style>