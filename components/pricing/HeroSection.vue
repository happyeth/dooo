<template>
  <section class="relative bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 md:py-28 flex flex-col lg:flex-row items-center gap-12">

      <!-- LEFT: Explosion Discount Card -->
      <div class="relative w-full lg:w-1/3">
        <!-- Fire explosion shapes -->
        <div class="absolute top-1/3 left-1/4 w-40 h-40 bg-red-500/30 rounded-full blur-2xl animate-pulse-explosion"></div>
        <div class="absolute bottom-1/4 right-1/4 w-48 h-48 bg-orange-500/30 rounded-full blur-2xl animate-pulse-explosion delay-2000"></div>

        <div class="relative">
          <!-- Explosion Card -->
          <div class="bg-gradient-to-tr from-red-600 via-orange-500 to-yellow-400 p-6 drop-shadow-[0_10px_15px_rgba(185,28,28,0.5)] transform animate-shake hover:scale-105 transition-transform duration-300 z-10 aspect-square starburst mx-auto max-w-md text-center flex flex-col justify-center items-center">
            <!-- Warning Badge -->
            <div class="inline-block px-3 py-1 bg-red-800 text-yellow-300 font-extrabold rounded-full mb-3 shadow-lg text-lg animate-pulse-fire">
              LIMITED-TIME OFFER
            </div>

            <!-- Main Headline -->
            <h2 class="text-3xl md:text-4xl font-extrabold text-white mb-2 animate-text-glow">
              50% OFF
            </h2>

            <!-- Subheadline / Message -->
            <p class="text-xl text-yellow-100 font-semibold">
              For Early Registrants Only!

            </p>
          </div>
        </div>
      </div>

      <!-- RIGHT: Founding Partners Hero -->
      <div class="relative w-full lg:w-2/3 text-center lg:text-left z-10">
        <!-- Decorative background shapes -->
        <div class="absolute top-0 left-0 w-64 h-64 bg-teal-200/30 rounded-full blur-3xl -translate-x-1/2 -translate-y-1/2"></div>

        <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight text-slate-900 mb-6">
          <span class="block">Exclusive Pricing for</span>
          <span class="block bg-clip-text text-transparent bg-gradient-to-r from-teal-600 to-green-500 animate-text-glow">
            Our Founding Partners
          </span>
        </h1>
        <p class="text-lg md:text-xl text-slate-600 max-w-3xl mx-auto">
          You're an innovator. We believe in rewarding those ready to change their practice for the better.
        </p>

        <!-- CTA buttons -->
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
/* Fire pulse animation */
@keyframes pulse-fire {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.05); opacity: 0.9; }
}
.animate-pulse-fire { animation: pulse-fire 1s infinite ease-in-out; }

/* Card shake animation */
@keyframes shake {
  0%,100% { transform: translateX(0) rotate(0deg); }
  20% { transform: translateX(-3px) rotate(-1deg); }
  40% { transform: translateX(3px) rotate(1deg); }
  60% { transform: translateX(-3px) rotate(-0.5deg); }
  80% { transform: translateX(3px) rotate(0.5deg); }
}
.animate-shake { animation: shake 1.5s infinite; }

/* Glowing headline */
@keyframes textGlow {
  0%,100% { text-shadow:0 0 6px #fff,0 0 12px #ffcc00,0 0 15px #ff3300; }
  50% { text-shadow:0 0 8px #fff,0 0 20px #ffcc00,0 0 28px #ff3300; }
}
.animate-text-glow { animation: textGlow 2s infinite ease-in-out; }

/* Explosive background pulse */
@keyframes pulse-explosion {
  0%,100% { transform: scale(1); opacity:0.6; }
  50% { transform: scale(1.15); opacity:0.9; }
}
.animate-pulse-explosion { animation: pulse-explosion 3s infinite ease-in-out; }
.delay-2000 { animation-delay: 2s; }

/* Starburst shape for explosion */
.starburst {
  clip-path: polygon(100% 50%,78.98% 57.76%,93.3% 75%,71.21% 71.21%,75% 93.3%,57.76% 78.98%,50% 100%,42.24% 78.98%,25% 93.3%,28.79% 71.21%,6.7% 75%,21.02% 57.76%,0% 50%,21.02% 42.24%,6.7% 25%,28.79% 28.79%,25% 6.7%,42.24% 21.02%,50% 0%,57.76% 21.02%,75% 6.7%,71.21% 28.79%,93.3% 25%,78.98% 42.24%);
}
</style>