<script setup>
import SiteNavigation from './components/SiteNavigation.vue';
import PreviewBanner from './components/PreviewBanner.vue';
import CurrentWeather from './components/CurrentWeather.vue';
import HourlyForecast from './components/HourlyForecast.vue';
</script>

<template>
  <SiteNavigation />
  <PreviewBanner />
  <main>
    <CurrentWeather />
    <HourlyForecast />
  </main>
</template>

<style>
main {
  flex: 1;
}
</style>
