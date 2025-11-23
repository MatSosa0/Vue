<template>
  <div class="min-h-screen bg-gray-100 p-6">
    <h1 class="text-2xl font-bold mb-6">Dashboard de Ventas</h1>

    <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
      <SalesChart />
    </div>
  </div>
</template>

<script setup>
import SalesChart from '../components/SalesChart.vue'
</script>
