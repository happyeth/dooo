<template>
  <section class="relative py-20 bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden">
    <!-- Decorative floating shapes -->
    <div class="absolute top-0 left-0 w-64 h-64 bg-teal-200/30 rounded-full blur-3xl -translate-x-1/2 -translate-y-1/2 animate-float"></div>
    <div class="absolute bottom-0 right-0 w-80 h-80 bg-green-300/30 rounded-full blur-3xl translate-x-1/3 translate-y-1/3 animate-float-delay"></div>

    <div class="relative z-10 max-w-3xl mx-auto text-center px-4 sm:px-6 lg:px-8">
      <div class="bg-blue-900 p-12 rounded-3xl shadow-2xl transform hover:-translate-y-2 transition-all duration-500">
        <h3 class="text-2xl md:text-3xl font-extrabold mb-6 text-white">
          Ready to Reclaim Your Time?
        </h3>
        <p class="text-xl md:text-2xl text-blue-100 mb-8">
          Join hundreds of physicians who are already saving hours each week with <span class="font-semibold text-teal-300">Doc2Doc Health</span>
        </p>
        <button 
          @click="navigateTo('/contact')" 
          class="bg-gradient-to-r from-yellow-400 to-yellow-300 hover:from-yellow-500 hover:to-yellow-400 text-teal-900 font-bold py-4 px-10 rounded-full text-lg transition-all duration-300 transform hover:scale-105 shadow-lg"
        >
          Book a Demo Today
        </button>
      </div>
    </div>
  </section>
</template>

<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()
const navigateTo = (path) => router.push(path)
</script>

<style scoped>
/* Floating animation for background shapes */
@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-15px); }
}
.animate-float { animation: float 6s ease-in-out infinite; }
.animate-float-delay { animation: float 8s ease-in-out infinite; }
</style>
