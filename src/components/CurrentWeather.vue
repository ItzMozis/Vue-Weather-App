<template>
  <div class="current-weather container">
    <div class="header-info">
      <h1>London</h1>
      <p class="date">Mon, August 08 10:44 AM</p>
    </div>
    
    <div class="temp-display">
      <span class="temperature">75&deg;</span>
    </div>

    <div class="description">
      <p>Feels like 75&deg;</p>
      <p>Broken Clouds</p>
    </div>

    <div class="weather-icon">
      <i class="fa-solid fa-cloud-sun"></i>
    </div>
  </div>
</template>

<style scoped>
.current-weather {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 3rem 0;
}

.header-info {
  text-align: center;
  margin-bottom: 2rem;
}

h1 {
  font-size: 2.25rem;
  font-weight: 400;
  margin-bottom: 0.25rem;
}

.date {
  font-size: 0.875rem;
  color: var(--text-secondary);
}

.temp-display {
  margin-bottom: 1.5rem;
}

.temperature {
  font-size: 6rem;
  font-weight: 300;
  line-height: 1;
}

.description {
  text-align: center;
  font-size: 0.875rem;
  color: var(--text-secondary);
  margin-bottom: 2rem;
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.weather-icon {
  font-size: 5rem;
  color: #fff;
  filter: drop-shadow(0 4px 6px rgba(0,0,0,0.1));
}
</style>
