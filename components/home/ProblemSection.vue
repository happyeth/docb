<template>
  <section class="py-16 bg-blue-50">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-12">
        <h2 class="text-3xl font-extrabold text-blue-900 sm:text-4xl">
          The Facts Behind Physician Burnout
        </h2>
        <div class="mt-4 h-1 w-20 bg-yellow-500 mx-auto"></div>
      </div>

      <div class="grid md:grid-cols-3 gap-8">
        <!-- Card 1: Bar Chart -->
        <div class="bg-white p-8 rounded-2xl shadow-lg border-t-4 border-blue-600">
          <h3 class="text-blue-900 text-xl font-semibold mb-4">45% of Physicians</h3>
          <Bar :data="barData" :options="barOptions" />
        </div>

        <!-- Card 2: Clock -->
        <div class="bg-white p-8 rounded-2xl shadow-lg border-t-4 border-yellow-500 flex flex-col items-center">
          <h3 class="text-blue-900 text-xl font-semibold mb-4">7.9 hrs / week</h3>
          <div class="w-28 h-28 rounded-full border-4 border-blue-200 flex items-center justify-center shadow-inner">
            <ClockIcon class="h-16 w-16 text-blue-600 animate-pulse" />
          </div>
          <p class="text-gray-600 mt-4 text-center">Average time spent on admin work</p>
        </div>

        <!-- Card 3: Donut Chart -->
        <div class="bg-white p-8 rounded-2xl shadow-lg border-t-4 border-blue-600">
          <h3 class="text-blue-900 text-xl font-semibold mb-4">20% of Doctors</h3>
          <Doughnut :data="pieData" :options="pieOptions" />
          <p class="text-gray-600 mt-4 text-center">Working after hours ("pajama time")</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ClockIcon } from '@heroicons/vue/24/outline'
import { Bar, Doughnut } from 'vue-chartjs'

// Bar chart data
const barData = {
  labels: ['Stress', 'Burnout', 'Others'],
  datasets: [
    {
      label: 'Physician Burnout',
      backgroundColor: '#2563eb',
      data: [45, 35, 20],
      borderRadius: 8
    }
  ]
}

const barOptions = {
  responsive: true,
  plugins: { legend: { display: false } }
}

// Pie chart data
const pieData = {
  labels: ['After Hours', 'Normal Hours'],
  datasets: [
    {
      backgroundColor: ['#2563eb', '#93c5fd'],
      data: [20, 80]
    }
  ]
}

const pieOptions = {
  responsive: true,
  plugins: { legend: { position: 'bottom' } }
}
</script>