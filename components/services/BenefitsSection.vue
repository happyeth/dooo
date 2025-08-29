<template>
  <section class="relative bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden py-20">
    <!-- Decorative background shapes -->
    <div class="absolute top-0 left-0 w-64 h-64 bg-teal-200/30 rounded-full blur-3xl -translate-x-1/2 -translate-y-1/2"></div>
    <div class="absolute bottom-0 right-0 w-80 h-80 bg-green-300/30 rounded-full blur-3xl translate-x-1/3 translate-y-1/3"></div>

    <div class="relative z-10 max-w-7xl mx-auto px-6 lg:px-8">
      <div class="text-center mb-12">
        <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900">
          How It Works
        </h2>
        <div class="mt-4 h-1 w-20 bg-yellow-400 mx-auto rounded-full animate-pulse"></div>
        <p class="mt-6 text-slate-600 max-w-3xl mx-auto">
          Our simple 3-step process gets you back to practicing medicine
        </p>
      </div>

      <!-- Steps -->
      <div class="grid md:grid-cols-3 gap-8 md:gap-12 relative">
        <!-- Connecting line -->
        <div class="hidden md:block absolute top-2 left-0 right-0 z-0">
          <div class="mx-auto w-2/3 h-1 bg-teal-200 rounded-full overflow-hidden">
            <div class="h-full bg-teal-600 animate-progress"></div>
          </div>
        </div>

        <!-- Step 1 -->
        <div class="relative z-10 text-center p-8 bg-white rounded-2xl shadow-lg border border-teal-100 transform hover:-translate-y-2 transition-transform duration-300">
          <div class="absolute -top-4 left-1/2 transform -translate-x-1/2 h-12 w-12 bg-teal-600 rounded-full flex items-center justify-center text-white font-bold text-xl shadow-md">
            1
          </div>
          <div class="mx-auto h-20 w-20 bg-teal-100 rounded-full flex items-center justify-center mb-6 mt-4">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10 text-teal-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 10l4.553-2.276A1 1 0 0121 8.618v6.764a1 1 0 01-1.447.894L15 14M5 18h8a2 2 0 002-2V8a2 2 0 00-2-2H5a2 2 0 00-2 2v8a2 2 0 002 2z" />
            </svg>
          </div>
          <h3 class="text-xl font-semibold text-slate-900 mb-4">Book a Demo</h3>
          <p class="text-slate-600">See how Doc2Doc Health integrates with your workflow in a quick demonstration.</p>
        </div>

        <!-- Step 2 -->
        <div class="relative z-10 text-center p-8 bg-white rounded-2xl shadow-lg border border-teal-100 transform hover:-translate-y-2 transition-transform duration-300">
          <div class="absolute -top-4 left-1/2 transform -translate-x-1/2 h-12 w-12 bg-teal-600 rounded-full flex items-center justify-center text-white font-bold text-xl shadow-md">
            2
          </div>
          <div class="mx-auto h-20 w-20 bg-teal-100 rounded-full flex items-center justify-center mb-6 mt-4">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10 text-teal-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
          </div>
          <h3 class="text-xl font-semibold text-slate-900 mb-4">Get Matched & Set Up</h3>
          <p class="text-slate-600">We match you with a physician-trained assistant and configure your EHR + AI workflow.</p>
        </div>

        <!-- Step 3 -->
        <div class="relative z-10 text-center p-8 bg-white rounded-2xl shadow-lg border border-teal-100 transform hover:-translate-y-2 transition-transform duration-300">
          <div class="absolute -top-4 left-1/2 transform -translate-x-1/2 h-12 w-12 bg-teal-600 rounded-full flex items-center justify-center text-white font-bold text-xl shadow-md">
            3
          </div>
          <div class="mx-auto h-20 w-20 bg-teal-100 rounded-full flex items-center justify-center mb-6 mt-4">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-10 w-10 text-teal-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
            </svg>
          </div>
          <h3 class="text-xl font-semibold text-slate-900 mb-4">Go Live & Reclaim Time</h3>
          <p class="text-slate-600">Start using our service in as little as 7 days and reclaim hours of your time every day.</p>
        </div>
      </div>

      <!-- CTA Button -->
      <div class="text-center mt-16">
        <button @click="$router.push('/contact')" class="bg-yellow-500 hover:bg-yellow-400 text-slate-900 font-bold py-4 px-10 rounded-full text-lg transition-all duration-300 transform hover:scale-105 shadow-lg">
          Start Your Journey Today
        </button>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'HowItWorksSection'
}
</script>

<style scoped>
@keyframes progress {
  from {
    width: 0;
  }
  to {
    width: 100%;
  }
}
.animate-progress {
  animation: progress 2s ease-out forwards;
}
</style>