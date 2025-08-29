<template>
  <section class="relative bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden py-20 md:py-28">
    <!-- Decorative floating shapes -->
    <div class="absolute top-0 left-0 w-64 h-64 bg-teal-200/30 rounded-full blur-3xl -translate-x-1/2 -translate-y-1/2 animate-float"></div>
    <div class="absolute bottom-0 right-0 w-80 h-80 bg-green-300/30 rounded-full blur-3xl translate-x-1/3 translate-y-1/3 animate-float-delay"></div>

    <!-- Heading -->
    <div class="relative z-10 text-center max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 mb-12">
      <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900">
        The Facts Behind Physician Burnout
      </h2>
      <div class="mt-4 h-1 w-20 bg-gradient-to-r from-teal-600 to-green-500 mx-auto rounded-full animate-pulse"></div>
    </div>

    <!-- Cards -->
    <div class="relative z-10 grid md:grid-cols-3 gap-8 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Card 1: Bar Chart -->
      <div
        class="bg-white p-8 rounded-3xl shadow-xl border-t-4 border-teal-600 transform hover:-translate-y-3 hover:shadow-2xl transition-all duration-500 animate-float-card"
      >
        <h3 class="text-teal-900 text-xl font-semibold mb-4">45% of Physicians</h3>
        <Bar :data="barData" :options="barOptions" />
      </div>

      <!-- Card 2: Clock -->
      <div
        class="bg-white p-8 rounded-3xl shadow-xl border-t-4 border-green-500 flex flex-col items-center transform hover:-translate-y-3 hover:shadow-2xl transition-all duration-500 animate-float-card-delay"
      >
        <h3 class="text-teal-900 text-xl font-semibold mb-4">7.9 hrs / week</h3>
        <div class="w-28 h-28 rounded-full border-4 border-teal-200 flex items-center justify-center shadow-inner ">
          <ClockIcon class="h-16 w-16 text-teal-600 animate-pulse" />
        </div>
        <p class="text-gray-600 mt-4 text-center">Average time spent on admin work</p>
      </div>

      <!-- Card 3: Donut Chart -->
      <div
        class="bg-white p-8 rounded-3xl shadow-xl border-t-4 border-teal-500 transform hover:-translate-y-3 hover:shadow-2xl transition-all duration-500 animate-float-card"
      >
        <h3 class="text-teal-900 text-xl font-semibold mb-4">20% of Doctors</h3>
        <Doughnut :data="pieData" :options="pieOptions" />
        <p class="text-gray-600 mt-4 text-center">Working after hours ("pajama time")</p>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ClockIcon } from '@heroicons/vue/24/outline'
import { Bar, Doughnut } from 'vue-chartjs'

// Chart data
const barData = {
  labels: ['Stress', 'Burnout', 'Others'],
  datasets: [
    {
      label: 'Physician Burnout',
      backgroundColor: '#14b8a6',
      data: [45, 35, 20],
      borderRadius: 8
    }
  ]
}
const barOptions = { responsive: true, plugins: { legend: { display: false } } }

const pieData = {
  labels: ['After Hours', 'Normal Hours'],
  datasets: [{ backgroundColor: ['#14b8a6', '#a7f3d0'], data: [20, 80] }]
}
const pieOptions = { responsive: true, plugins: { legend: { position: 'bottom' } } }
</script>

<style scoped>
/* Floating animations */
@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-15px); }
}
.animate-float { animation: float 6s ease-in-out infinite; }
.animate-float-delay { animation: float 8s ease-in-out infinite; }
.animate-float-card { animation: float 4s ease-in-out infinite; }
.animate-float-card-delay { animation: float 5s ease-in-out infinite; }
</style>
