<template>
  <section class="relative py-19 bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden">
    <!-- Floating decorative shapes -->
    <div class="max-w-7xl mx-auto px-6 lg:px-8">
      <div class="bg-gradient-to-r from-blue-900 to-blue-700 rounded-3xl p-8 md:p-12 text-white shadow-2xl hover:shadow-emerald-400 transition-shadow duration-500 transform hover:-translate-y-1">
        <div class="md:flex items-center justify-between">
          <div class="md:w-2/3 mb-8 md:mb-0">
            <h2 class="text-3xl md:text-4xl font-extrabold mb-4 tracking-tight animate-text-glow">
              Need a Custom Solution?
            </h2>
            <p class="text-blue-100 text-lg md:text-xl leading-relaxed animate-fade-in">
              Our goal is to provide a service that is both effective and affordable. 
              Contact us directly to discuss how <span class="font-semibold">Doc2Doc</span> can transform your practice with a tailored plan.
            </p>
          </div>
          <div class="md:w-1/3 text-center md:text-right">
            <button 
              @click="navigateTo('/contact')" 
              class="px-8 py-4 bg-yellow-400 text-blue-900 font-bold rounded-xl shadow-lg hover:bg-yellow-500 hover:shadow-xl hover:scale-105 transform transition-all duration-300 animate-pulse-slow"
            >
              Get Custom Quote
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { useRouter } from 'vue-router'
const router = useRouter()

const navigateTo = (path) => {
  router.push(path)
}
</script>

<style scoped>
@keyframes pulse-slow {
  0%, 100% { transform: scale(1); opacity: 0.7; }
  50% { transform: scale(1.05); opacity: 1; }
}
.animate-pulse-slow {
  animation: pulse-slow 4s infinite ease-in-out;
}

@keyframes fade-in {
  0% { opacity: 0; transform: translateY(10px); }
  100% { opacity: 1; transform: translateY(0); }
}
.animate-fade-in {
  animation: fade-in 1s ease forwards;
}

@keyframes textGlow {
  0%, 100% { text-shadow: 0 0 5px rgba(13,148,136,0.5), 0 0 10px rgba(34,197,94,0.5); }
  50% { text-shadow: 0 0 10px rgba(13,148,136,0.8), 0 0 20px rgba(34,197,94,0.7); }
}
.animate-text-glow {
  animation: textGlow 2.5s infinite ease-in-out;
}
</style>
