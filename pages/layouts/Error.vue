<template>
  <div class="bg-white min-h-screen flex flex-col justify-center items-center">

    <!-- Floating background circles -->
    <div class="absolute top-0 left-0 w-64 h-64 bg-teal-200/30 rounded-full blur-3xl -translate-x-1/2 -translate-y-1/2 animate-pulse-slow"></div>
    <div class="absolute bottom-0 right-0 w-80 h-80 bg-green-200/30 rounded-full blur-3xl translate-x-1/3 translate-y-1/3 animate-pulse-slow delay-1000"></div>

    <div class="relative text-center px-6 py-24 sm:py-32 lg:px-8">
      <div class="flex items-center justify-center mb-6">
        <span class="text-2xl font-bold text-green-600">doc2doc.health</span>
        <span class="ml-3 px-3 py-1 rounded-full bg-green-900/20 text-green-500 text-xs font-medium">Physician-Led</span>
      </div>

      <h1 class="text-6xl font-extrabold tracking-tight text-teal-900 mb-6">
        Oops!
      </h1>
      <h2 class="text-4xl font-bold bg-clip-text text-transparent bg-gradient-to-r from-teal-600 to-green-500 animate-text-glow mb-6">
        Page Not Found
      </h2>
      <p class="text-lg text-slate-700 max-w-xl mx-auto mb-10">
        The page you are looking for might have been moved, renamed, or never existed. Let's get you back on track.
      </p>

      <!-- CTA Button -->
      <button @click="$router.push('/')"
        class="px-8 py-3 rounded-full text-lg font-semibold text-white bg-gradient-to-r from-teal-600 to-green-500 hover:from-teal-700 hover:to-green-600 shadow-lg hover:shadow-xl transform hover:scale-105 transition-all duration-300">
        Go Home
      </button>
    </div>

    <!-- Optional: Footer / Contact Info -->
    <footer class="mt-auto py-6 text-center text-slate-600">
      &copy; {{ new Date().getFullYear() }} doc2doc.health. All rights reserved.
    </footer>
  </div>
</template>

<script setup>
</script>

<style>
@keyframes textGlow {
  0%, 100% { text-shadow: 0 0 5px rgba(13,148,136,0.5), 0 0 10px rgba(34,197,94,0.5); }
  50% { text-shadow: 0 0 10px rgba(13,148,136,0.8), 0 0 20px rgba(34,197,94,0.7); }
}
.animate-text-glow { animation: textGlow 2.5s infinite ease-in-out; }

@keyframes pulse-slow {
  0%, 100% { transform: scale(1); opacity: 0.6; }
  50% { transform: scale(1.05); opacity: 0.8; }
}
.animate-pulse-slow { animation: pulse-slow 5s infinite ease-in-out; }
.delay-1000 { animation-delay: 1s; }
</style>
