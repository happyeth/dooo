<template>
  <section class="relative bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden">
    <!-- Floating decorative blobs -->
    <div class="absolute top-0 left-0 w-64 h-64 bg-teal-200/30 rounded-full blur-3xl -translate-x-1/2 -translate-y-1/2 animate-float-slow"></div>
    <div class="absolute bottom-0 right-0 w-80 h-80 bg-green-300/30 rounded-full blur-3xl translate-x-1/3 translate-y-1/3 animate-float-slow delay-5000"></div>

    <!-- Background image overlay -->
    <div class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1579684385127-1ef15d508118?ixlib=rb-1.2.1&auto=format&fit=crop&w=1500&q=80')] bg-cover bg-center opacity-20"></div>

    <!-- Content -->
    <div class="relative z-10 max-w-7xl mx-auto px-6 py-32 sm:py-40 lg:px-8 text-center">
      <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight mb-6">
        <span class="block">About</span>
        <span class="block bg-clip-text text-transparent bg-gradient-to-r from-teal-600 to-green-500 animate-text-glow">Doc2Doc</span>
      </h1>
      <p class="text-lg sm:text-xl md:text-2xl text-slate-700 max-w-3xl mx-auto mb-8">
        Physician-powered solutions designed by doctors, for doctors — enabling you to focus on what matters most: <span class="font-semibold text-teal-600">patient care</span>.
      </p>
      <!-- CTA button -->
      <NuxtLink
        to="/contact"
        class="inline-block px-8 py-4 rounded-full text-lg font-semibold bg-gradient-to-r from-teal-600 to-green-500 text-white hover:from-teal-700 hover:to-green-600 shadow-lg hover:shadow-2xl transform hover:scale-105 transition-all duration-300"
      >
        Contact Our Team
      </NuxtLink>
    </div>

    
  </section>
</template>

<script setup>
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

/* Floating animation for decorative blobs */
@keyframes float-slow {
  0%, 100% { transform: translateY(0) }
  50% { transform: translateY(-15px) }
}
.animate-float-slow { animation: float-slow 8s ease-in-out infinite }
.delay-5000 { animation-delay: 5s }
</style>
