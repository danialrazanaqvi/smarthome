<template>
  <div class="av-container">
    <header class="av-header">
      <h3>{{ name }}</h3>
      <button @click="togglePower" @touchstart="togglePower" class="power-btn">
        <span class="power-icon">⏻</span>
        {{ isPoweredOn ? 'On' : 'Off' }}
      </button>
    </header>

    <div class="tv-remote-widget" :class="{ 'tv-on': isPoweredOn }">
      <div class="remote-controls">
        <div v-if="isPoweredOn" class="controls-section">
          <div class="arrow-keys">
            <button class="control-btn up" title="Up">&#11205;</button>
            <button class="control-btn left" title="Left">&#11207;</button>
            <button class="control-btn ok" title="OK">&#11045;</button>
            <button class="control-btn right" title="Right">&#11208;</button>
            <button class="control-btn down" title="Down">&#11206;</button>
          </div>

          <div class="menu-controls">
            <button class="control-btn">Menu</button>
            <button class="control-btn">Play/Pause</button>
          </div>

          <div class="volume-section">
            <label>Volume: {{ volume }}</label>
            <div class="button-group">
              <button
                @click="toggleMute"
                @touchstart="toggleMute"
                class="control-btn"
                :class="{ muted: isMuted }"
              >
                {{ isMuted ? 'Muted' : 'Sound' }}
              </button>
              <button @click="decreaseVolume" @touchstart="decreaseVolume" class="control-btn">−</button>
              <input type="range" min="0" max="100" v-model="volume" @input="updateVolume" class="volume-slider" />
              <button @click="increaseVolume" @touchstart="increaseVolume" class="control-btn">+</button>
            </div>
          </div>
        </div>

        <div v-else class="offline-message">
          <p>Turn on the TV to access controls</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

interface Props {
  name?: string
  initialPower?: boolean
  initialVolume?: number
}

const props = withDefaults(defineProps<Props>(), {
  name: 'Vip Port A/V',
  initialPower: false,
  initialVolume: 50
})

const isPoweredOn = ref(props.initialPower)
const volume = ref(props.initialVolume)
const isMuted = ref(false)

const togglePower = () => {
  isPoweredOn.value = !isPoweredOn.value
}

const toggleMute = () => {
  isMuted.value = !isMuted.value
}

const increaseVolume = () => {
  if (volume.value < 100) {
    volume.value++
  }
}

const decreaseVolume = () => {
  if (volume.value > 0) {
    volume.value--
  }
}

const updateVolume = () => {
  // Update handler
}
</script>

<style scoped>
.av-container {
  width: 100%;
  padding: var(--spacing-md);
}

.av-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: var(--spacing-lg);
  gap: var(--spacing-md);
}

.av-header h3 {
  color: var(--color-text-primary);
  font-size: var(--font-size-lg);
  margin: 0;
}

.power-btn {
  display: flex;
  align-items: center;
  gap: var(--spacing-xs);
  background: var(--color-bg-tertiary);
  color: var(--color-text-primary);
  border: 1px solid var(--color-border-primary);
  padding: var(--spacing-sm) var(--spacing-md);
  border-radius: var(--radius-sm);
  cursor: pointer;
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-medium);
  transition: all var(--transition-base);
}

.power-btn:hover {
  background: var(--color-bg-active);
  border-color: var(--color-accent-primary);
}

.power-icon {
  font-size: var(--font-size-lg);
}

.tv-remote-widget {
  border: 1px solid var(--color-border-primary);
  border-radius: var(--radius-md);
  padding: var(--spacing-lg);
  background: linear-gradient(135deg, var(--color-bg-secondary) 0%, var(--color-bg-tertiary) 100%);
  color: var(--color-text-primary);
  transition: all var(--transition-base);
}

.tv-remote-widget.tv-on {
  border-color: var(--color-accent-primary);
  box-shadow: 0 0 20px rgba(0, 150, 255, 0.1);
}

.remote-controls {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-lg);
}

.controls-section {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-lg);
}

.arrow-keys {
  display: grid;
  justify-content: center;
  align-content: center;
  gap: var(--spacing-md);
  grid-template-columns: repeat(3, 80px);
  grid-template-rows: repeat(3, 80px);
}

.arrow-keys .control-btn {
  width: 100%;
  height: 100%;
  border: none;
  border-radius: var(--radius-md);
  background: var(--color-bg-tertiary);
  color: var(--color-text-primary);
  font-size: var(--font-size-xl);
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all var(--transition-base);
  border: 1px solid var(--color-border-primary);
}

.arrow-keys .control-btn:hover {
  background: var(--color-bg-active);
  border-color: var(--color-accent-primary);
}

.arrow-keys .up {
  grid-column: 2;
  grid-row: 1;
}

.arrow-keys .left {
  grid-column: 1;
  grid-row: 2;
}

.arrow-keys .ok {
  grid-column: 2;
  grid-row: 2;
  background: var(--color-accent-primary);
  color: var(--color-bg-primary);
  font-weight: var(--font-weight-semibold);
}

.arrow-keys .ok:hover {
  background: var(--color-accent-primary);
  opacity: 0.9;
}

.arrow-keys .right {
  grid-column: 3;
  grid-row: 2;
}

.arrow-keys .down {
  grid-column: 2;
  grid-row: 3;
}

.menu-controls {
  display: flex;
  gap: var(--spacing-md);
  justify-content: center;
}

.control-btn {
  background: var(--color-bg-tertiary);
  color: var(--color-text-primary);
  border: 1px solid var(--color-border-primary);
  padding: var(--spacing-sm) var(--spacing-md);
  border-radius: var(--radius-sm);
  cursor: pointer;
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-medium);
  transition: all var(--transition-base);
}

.control-btn:hover {
  background: var(--color-bg-active);
  border-color: var(--color-border-secondary);
}

.control-btn:active {
  background: var(--color-bg-secondary);
}

.control-btn.muted {
  background: var(--color-accent-warm);
  border-color: var(--color-accent-warm);
  color: var(--color-text-primary);
}

.volume-section {
  background: var(--color-bg-active);
  padding: var(--spacing-md);
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border-primary);
}

.volume-section label {
  display: block;
  font-weight: var(--font-weight-medium);
  margin-bottom: var(--spacing-md);
  font-size: var(--font-size-sm);
  color: var(--color-text-secondary);
}

.button-group {
  display: flex;
  gap: var(--spacing-sm);
  align-items: center;
}

.volume-slider {
  flex: 1;
  height: 6px;
  cursor: pointer;
  accent-color: var(--color-accent-primary);
}

.offline-message {
  text-align: center;
  padding: var(--spacing-xl);
}

.offline-message p {
  color: var(--color-text-tertiary);
  font-style: italic;
  margin: 0;
}

/* Responsive */
@media (max-width: 768px) {
  .arrow-keys {
    grid-template-columns: repeat(3, 60px);
    grid-template-rows: repeat(3, 60px);
    gap: var(--spacing-sm);
  }

  .tv-remote-widget {
    padding: var(--spacing-md);
  }

  .menu-controls {
    flex-direction: column;
  }

  .control-btn {
    font-size: var(--font-size-xs);
    padding: var(--spacing-xs) var(--spacing-sm);
  }
}

@media (max-width: 480px) {
  .av-header {
    flex-direction: column;
    align-items: flex-start;
  }

  .arrow-keys {
    grid-template-columns: repeat(3, 50px);
    grid-template-rows: repeat(3, 50px);
  }
}
</style>
