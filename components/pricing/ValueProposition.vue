<template>
  <section class="relative py-12 bg-gradient-to-br from-yellow-50 via-white to-red-50 overflow-hidden">
    <!-- Fire explosion shapes -->
    <div class="absolute top-1/3 left-1/4 w-40 h-40 bg-red-500/40 rounded-full blur-2xl animate-pulse-explosion"></div>
    <div class="absolute bottom-1/4 right-1/3 w-48 h-48 bg-orange-500/40 rounded-full blur-2xl animate-pulse-explosion delay-2000"></div>

    <div class="relative max-w-2xl mx-auto px-4">
      <!-- Explosion Card -->
      <div class="bg-gradient-to-tr from-red-600 via-orange-500 to-yellow-400 rounded-2xl p-8 shadow-xl shadow-red-700/50 transform animate-shake hover:scale-105 transition-transform duration-300">
        <!-- Warning Badge -->
        <div class="inline-block px-4 py-2 bg-red-800 text-yellow-300 font-extrabold rounded-full mb-4 shadow-lg text-xl animate-pulse-fire">
          ⚠️ LIMITED-TIME OFFER ⚠️
        </div>

        <!-- Main Headline -->
        <h2 class="text-4xl md:text-5xl font-extrabold text-white mb-3 animate-text-glow">
          50% OFF
        </h2>

        <!-- Subheadline / Message -->
        <p class="text-2xl text-yellow-100 font-semibold">
          For Early Registrants Only!
          <span class="block text-red-900 font-bold mt-1">
            Act Now — This Exclusive Pricing Won't Last!
          </span>
        </p>
      </div>
    </div>
  </section>
</template>

<script setup>
// No script needed
</script>

<style scoped>
/* Fire pulse animation */
@keyframes pulse-fire {
  0%, 100% { transform: scale(1); opacity: 1; }
  50% { transform: scale(1.05); opacity: 0.9; }
}
.animate-pulse-fire {
  animation: pulse-fire 1s infinite ease-in-out;
}

/* Card shake animation */
@keyframes shake {
  0%, 100% { transform: translateX(0) rotate(0deg); }
  20% { transform: translateX(-3px) rotate(-1deg); }
  40% { transform: translateX(3px) rotate(1deg); }
  60% { transform: translateX(-3px) rotate(-0.5deg); }
  80% { transform: translateX(3px) rotate(0.5deg); }
}
.animate-shake {
  animation: shake 1.5s infinite;
}

/* Glowing headline */
@keyframes textGlow {
  0%, 100% {
    text-shadow: 0 0 6px #fff, 0 0 12px #ffcc00, 0 0 15px #ff3300;
  }
  50% {
    text-shadow: 0 0 8px #fff, 0 0 20px #ffcc00, 0 0 28px #ff3300;
  }
}
.animate-text-glow {
  animation: textGlow 2s infinite ease-in-out;
}

/* Explosive background pulse */
@keyframes pulse-explosion {
  0%, 100% { transform: scale(1); opacity: 0.6; }
  50% { transform: scale(1.15); opacity: 0.9; }
}
.animate-pulse-explosion {
  animation: pulse-explosion 3s infinite ease-in-out;
}
.delay-2000 {
  animation-delay: 2s;
}
</style>
