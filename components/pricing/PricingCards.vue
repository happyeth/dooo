<template>
  <section class="relative py-2 bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden">
    <!-- Floating decorative shapes -->

    <div class="relative max-w-7xl mx-auto px-6 lg:px-8">
      <div class="text-center mb-16">
        
        <div class="h-1 w-24 bg-gradient-to-r from-teal-600 to-green-500 mx-auto mt-6 rounded-full"></div>
      </div>

      <div class="grid md:grid-cols-3 gap-10">
        <!-- Starter Plan -->
        <div class="bg-white rounded-3xl shadow-2xl border-2 border-blue-200 hover:shadow-emerald-400 hover:-translate-y-2 transition-all duration-500 overflow-hidden">
          <div class="px-8 py-10">
            <h3 class="text-2xl font-bold text-blue-900 mb-2">Starter Plan</h3>
            <p class="text-slate-600 mb-6">Perfect for individual practitioners</p>
            <div class="mb-6">
              <span class="text-4xl font-extrabold text-blue-900">$750</span>
              <span class="block text-slate-500">per month per provider</span>
            </div>
            <ul class="space-y-4 mb-8">
              <li class="flex items-start animate-fade-in">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-teal-500 mr-3 mt-0.5 animate-ping-slow" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                </svg>
                <span>Live scribing (real-time or asynchronous)</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-teal-500 mr-3 mt-0.5 animate-ping-slow" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                </svg>
                <span>Inbox support</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-teal-500 mr-3 mt-0.5 animate-ping-slow" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                </svg>
                <span>HIPAA compliant</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-teal-500 mr-3 mt-0.5 animate-ping-slow" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                </svg>
                <span>Physician-trained assistants</span>
              </li>
            </ul>
          </div>
          <div class="px-8 pb-10">
            <button 
              @click="$router.push('/contact')" 
              class="w-full px-6 py-3 font-semibold border-2 border-blue-900 text-blue-900 hover:bg-blue-50 rounded-xl transition-all duration-300"
            >
              Get Started
            </button>
          </div>
        </div>

        <!-- Pro Plan (Most Popular) -->
        <div class="bg-gradient-to-tr from-yellow-400 via-yellow-300 to-green-200 rounded-3xl shadow-2xl border-2 border-yellow-400 transform scale-105 z-10 hover:scale-110 hover:shadow-emerald-500 transition-all duration-500 overflow-hidden">
          <div class="bg-yellow-400 text-blue-900 px-4 py-2 text-center font-bold tracking-wider">
            MOST POPULAR
          </div>
          <div class="px-8 py-10">
            <h3 class="text-2xl font-bold text-blue-900 mb-2">Pro Plan</h3>
            <p class="text-slate-700 mb-6">Complete administrative support</p>
            <div class="mb-6">
              <span class="text-4xl font-extrabold text-blue-900">$1,250</span>
              <span class="block text-slate-600">per month per provider</span>
            </div>
            <ul class="space-y-4 mb-8">
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-teal-500 mr-3 mt-0.5 animate-ping-slow" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                </svg>
                <span>Everything in Starter Plan</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-teal-500 mr-3 mt-0.5 animate-ping-slow" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                </svg>
                <span>Labs & imaging follow-up</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-teal-500 mr-3 mt-0.5 animate-ping-slow" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                </svg>
                <span>Task management & Priority support</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-teal-500 mr-3 mt-0.5 animate-ping-slow" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                </svg>
                <span>AI review & proofing</span>
              </li>
            </ul>
          </div>
          <div class="px-8 pb-10">
            <button 
              @click="$router.push('/contact')" 
              class="w-full px-6 py-3 font-semibold bg-blue-900 text-white hover:bg-blue-800 shadow-lg rounded-xl transition-colors"
            >
              Get Started
            </button>
          </div>
        </div>

        <!-- Enterprise Plan -->
        <div class="bg-white rounded-3xl shadow-2xl border-2 border-blue-200 hover:shadow-emerald-400 hover:-translate-y-2 transition-all duration-500 overflow-hidden">
          <div class="px-8 py-10">
            <h3 class="text-2xl font-bold text-blue-900 mb-2">Enterprise</h3>
            <p class="text-slate-600 mb-6">For groups & health systems</p>
            <div class="mb-6">
              <span class="text-4xl font-extrabold text-blue-900">Custom</span>
              <span class="block text-slate-500">pricing for groups & systems</span>
            </div>
            <ul class="space-y-4 mb-8">
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-teal-500 mr-3 mt-0.5 animate-ping-slow" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                </svg>
                <span>Everything in Pro Plan</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-teal-500 mr-3 mt-0.5 animate-ping-slow" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                </svg>
                <span>Customized workflow solutions</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-teal-500 mr-3 mt-0.5 animate-ping-slow" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                </svg>
                <span>Dedicated account manager</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-teal-500 mr-3 mt-0.5 animate-ping-slow" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                </svg>
                <span>Bulk discount pricing</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-teal-500 mr-3 mt-0.5 animate-ping-slow" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"/>
                </svg>
                <span>API integration options</span>
              </li>
            </ul>
          </div>
          <div class="px-8 pb-10">
            <button 
              @click="$router.push('/contact')" 
              class="w-full px-6 py-3 font-semibold border-2 border-blue-900 text-blue-900 hover:bg-blue-50 rounded-xl transition-colors"
            >
              Contact Sales
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'PricingSection'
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
</style>
