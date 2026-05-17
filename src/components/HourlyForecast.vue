<template>
  <div class="hourly-forecast container">
    <h2 class="title">Hourly Forecast</h2>
    <div class="forecast-scroll">
      <div class="forecast-item" v-for="hour in forecastData" :key="hour.time">
        <span class="time">{{ hour.time }}</span>
        <i class="fa-solid fa-cloud-sun icon"></i>
        <span class="temp">{{ hour.temp }}&deg;</span>
      </div>
    </div>
  </div>
</template>

<script setup>
const forecastData = [
  { time: '10 AM', temp: '75' },
  { time: '11 AM', temp: '75' },
  { time: '12 PM', temp: '76' },
  { time: '1 PM', temp: '77' },
  { time: '2 PM', temp: '79' },
  { time: '3 PM', temp: '82' },
  { time: '4 PM', temp: '84' },
  { time: '5 PM', temp: '84' },
  { time: '6 PM', temp: '81' },
];
</script>

<style scoped>
.hourly-forecast {
  border-top: 1px solid var(--header-bg);
  padding: 2rem 0;
  margin-top: 2rem;
}

.title {
  font-size: 0.875rem;
  font-weight: 400;
  margin-bottom: 1.5rem;
}

.forecast-scroll {
  display: flex;
  gap: 2rem;
  overflow-x: auto;
  padding-bottom: 1rem;
  scrollbar-width: thin;
  scrollbar-color: rgba(255, 255, 255, 0.5) transparent;
}

.forecast-scroll::-webkit-scrollbar {
  height: 6px;
}

.forecast-scroll::-webkit-scrollbar-track {
  background: transparent;
}

.forecast-scroll::-webkit-scrollbar-thumb {
  background-color: rgba(255, 255, 255, 0.5);
  border-radius: 10px;
}

.forecast-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  min-width: 3rem;
}

.time {
  font-size: 0.875rem;
}

.icon {
  font-size: 1.5rem;
  color: #fff;
}

.temp {
  font-size: 1rem;
  font-weight: 500;
}
</style>
