<template>
  <section class="relative bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden">
    <!-- Decorative background shapes -->
    <div class="absolute top-0 left-0 w-64 h-64 bg-teal-200/30 rounded-full blur-3xl -translate-x-1/2 -translate-y-1/2"></div>
    <!-- Content -->
    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 md:py-28 text-center">
      <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight text-slate-900">
        Physician-Powered
        <span class="block bg-clip-text text-transparent bg-gradient-to-r from-teal-600 to-green-500 animate-text-glow">
          Medical Scribing
        </span>
      </h1>

      <p class="mt-6 max-w-2xl mx-auto text-lg md:text-xl text-slate-600">
        Unparalleled clinical documentation by physicians, for physicians — so you can focus on what matters most: 
        <span class="font-semibold text-teal-600">patient care</span>.
      </p>

      <!-- CTA buttons -->
      <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center">
        <button
          @click="navigateTo('/contact')"
          class="px-8 py-3 rounded-full text-lg font-semibold text-white bg-gradient-to-r from-teal-600 to-green-500 hover:from-teal-700 hover:to-green-600 transition-all duration-300 shadow-lg hover:shadow-xl transform hover:scale-105"
        >
          Contact Us
        </button>
        <button
          @click="navigateTo('/services')"
          class="px-8 py-3 rounded-full text-lg font-semibold text-teal-700 border-2 border-teal-500 hover:bg-teal-50 transition-all duration-300"
        >
          Learn More
        </button>
      </div>
    </div>

    <!-- Wave SVG divider -->
    
  </section>
</template>

<script>
export default {
  name: 'ServicesHeroSection',
  methods: {
    navigateTo(path) {
      this.$router.push(path);
    }
  }
}
</script>

<style scoped>
@keyframes textGlow {
  0%, 100% {
    text-shadow: 0 0 5px rgba(13,148,136,0.5),
                 0 0 10px rgba(34,197,94,0.5);
  }
  50% {
    text-shadow: 0 0 10px rgba(13,148,136,0.8),
                 0 0 20px rgba(34,197,94,0.7);
  }
}
.animate-text-glow {
  animation: textGlow 2.5s infinite ease-in-out;
}
</style>
