<template>
  <header class="header">
    <nav class="container nav-container">
      <div class="logo">
        <i class="fa-solid fa-sun icon"></i>
        <span>The Local Weather</span>
      </div>
      <div class="actions">
        <button class="action-btn">
          <i class="fa-solid fa-circle-info"></i>
        </button>
        <button class="action-btn">
          <i class="fa-solid fa-plus"></i>
        </button>
      </div>
    </nav>
  </header>
</template>

<style scoped>
.header {
  background-color: var(--header-bg);
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
  position: sticky;
  top: 0;
  z-index: 10;
}

.nav-container {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-top: 1rem;
  padding-bottom: 1rem;
}

.logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  font-size: 1.25rem;
  font-weight: 500;
  color: white;
}

.icon {
  font-size: 1.5rem;
}

.actions {
  display: flex;
  gap: 1.5rem;
}

.action-btn {
  font-size: 1.25rem;
  transition: opacity 0.2s;
}

.action-btn:hover {
  opacity: 0.8;
}
</style>
