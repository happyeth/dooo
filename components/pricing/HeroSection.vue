<template>
  <section class="relative bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 md:py-28 flex flex-col lg:flex-row items-center gap-12">

      <div class="relative w-full lg:w-1/3">
        <div class="absolute top-1/3 left-1/4 w-40 h-40 bg-yellow-500/30 rounded-full blur-2xl animate-pulse-golden"></div>
        <div class="absolute bottom-1/4 right-1/4 w-48 h-48 bg-amber-700/30 rounded-full blur-2xl animate-pulse-golden delay-2000"></div>

        <div class="relative">
          <div class="bg-gradient-to-tr from-yellow-400 via-amber-500 to-yellow-600 p-6 rounded-3xl drop-shadow-[0_10px_15px_rgba(180,100,0,0.5)] transform hover:scale-105 transition-transform duration-300 z-10 aspect-square mx-auto max-w-md text-center flex flex-col justify-center items-center">
            <div class="inline-block px-4 py-1.5 bg-amber-800 text-yellow-300 font-extrabold rounded-full mb-3 shadow-lg text-lg animate-pulse-gold">
              EXCLUSIVE ACCESS
            </div>

            <h2 class="text-3xl md:text-4xl font-extrabold text-white mb-2 animate-text-gold-glow">
              50% OFF
            </h2>

            <p class="text-xl text-yellow-100 font-semibold">
              For Our Founding Partners
            </p>
          </div>
        </div>
      </div>

      <div class="relative w-full lg:w-2/3 text-center lg:text-left z-10">
        <div class="absolute top-0 left-0 w-64 h-64 bg-teal-200/30 rounded-full blur-3xl -translate-x-1/2 -translate-y-1/2"></div>

        <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight text-slate-900 mb-6">
          <span class="block">Exclusive Pricing for</span>
          <span class="block bg-clip-text text-transparent bg-gradient-to-r from-teal-600 to-green-500 ">
            Our Founding Partners
          </span>
        </h1>
        <p class="text-lg md:text-xl text-slate-600 max-w-3xl mx-auto">
          You're an innovator. We believe in rewarding those ready to change their practice for the better.
        </p>

        <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
          <NuxtLink
            to="/contact"
            class="px-8 py-3 rounded-full text-lg font-semibold text-white bg-gradient-to-r from-teal-600 to-green-500 hover:from-teal-700 hover:to-green-600 transition-all duration-300 shadow-lg hover:shadow-xl transform hover:scale-105"
          >
            Get Started
          </NuxtLink>

          <NuxtLink
            to="/contact"
            class="px-8 py-3 rounded-full text-lg font-semibold text-teal-700 border-2 border-teal-500 hover:bg-teal-50 transition-all duration-300"
          >
            Learn More
          </NuxtLink>
        </div>

      </div>

    </div>
  </section>
</template>

<script setup>
// No script needed for static layout
</script>

<style scoped>
/* Golden badge pulse animation */
@keyframes pulse-gold {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.05); opacity: 0.9; }
}
.animate-pulse-gold { animation: pulse-gold 1s infinite ease-in-out; }

/* Glowing golden headline */
@keyframes textGoldGlow {
  0%,100% { text-shadow: 0 0 6px #fff, 0 0 12px #ffdd55, 0 0 15px #ffb700; }
  50% { text-shadow: 0 0 8px #fff, 0 0 20px #ffdd55, 0 0 28px #ffb700; }
}
.animate-text-gold-glow { animation: textGoldGlow 2s infinite ease-in-out; }

/* Golden background pulse */
@keyframes pulse-golden {
  0%,100% { transform: scale(1); opacity: 0.6; }
  50% { transform: scale(1.15); opacity: 0.9; }
}
.animate-pulse-golden { animation: pulse-golden 3s infinite ease-in-out; }
.delay-2000 { animation-delay: 2s; }

/* Original green glow animation is kept for the main headline */


.animate-text-glow {
  animation: textGlow 2.5s infinite ease-in-out;
}
</style>