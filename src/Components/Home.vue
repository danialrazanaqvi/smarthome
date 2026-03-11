<template>
  <div class="home">
    <div class="home-card">
      <h1>Welcome to Dashboard</h1>
      <p>Control your home automation system</p>
    </div>
  </div>
</template>

<style scoped>
.home {
  width: 100%;
  padding: var(--spacing-md);
}

.home-card {
  background: linear-gradient(135deg, var(--color-bg-secondary) 0%, var(--color-bg-tertiary) 100%);
  border: 1px solid var(--color-border-primary);
  border-radius: var(--radius-lg);
  padding: var(--spacing-xl);
  backdrop-filter: blur(10px);
  transition: all var(--transition-base);
}

.home-card:hover {
  border-color: var(--color-accent-primary);
  box-shadow: 0 0 20px rgba(0, 150, 255, 0.1);
}

.home-card h1 {
  margin-bottom: var(--spacing-md);
  font-size: var(--font-size-2xl);
  color: var(--color-text-primary);
}

.home-card p {
  font-size: var(--font-size-base);
  color: var(--color-text-secondary);
}

/* Responsive */
@media (max-width: 640px) {
  .home-card {
    padding: var(--spacing-lg);
  }

  .home-card h1 {
    font-size: var(--font-size-xl);
  }
}
</style>