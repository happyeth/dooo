<template>
  <section class="relative bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden py-20 md:py-28">
    <!-- Floating decorative shapes -->
    <div class="absolute top-0 left-0 w-64 h-64 bg-teal-200/30 rounded-full blur-3xl -translate-x-1/2 -translate-y-1/2 animate-float"></div>
    <div class="absolute bottom-0 right-0 w-80 h-80 bg-green-300/30 rounded-full blur-3xl translate-x-1/3 translate-y-1/3 animate-float-delay"></div>

    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
      <div class="mb-12">
        <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900">
          Put Your Burden On Us
        </h2>
        <div class="mt-4 h-1 w-24 bg-gradient-to-r from-teal-600 to-green-500 mx-auto rounded-full animate-pulse"></div>
        <p class="mt-6 max-w-3xl mx-auto text-lg md:text-xl text-slate-700">
          Save a minimum of 10 hours a week with our specialized MD scribe service. 
          <span class="font-semibold text-teal-600">doc2doc.health</span> is designed to give you back the time you deserve, both in your clinical practice and in your personal life.
        </p>
      </div>

      <div class="grid md:grid-cols-2 gap-12">
        <!-- Left Card: Benefits -->
        <div class="bg-white rounded-3xl p-8 shadow-xl transform hover:-translate-y-3 hover:shadow-2xl transition-all duration-500 animate-float-card">
          <h3 class="text-xl font-bold text-teal-900 mb-4">Our Physician Scribe Difference</h3>
          <p class="text-slate-700 mb-6">
            Our scribes are not just assistants—they are critically trained physicians who understand what is medically relevant. They seamlessly handle your administrative workload so you can focus on what matters most.
          </p>
          <div class="space-y-4">
            <div class="flex items-start">
              <div class="flex-shrink-0 mt-1">
                <div class="h-5 w-5 rounded-full bg-gradient-to-r from-yellow-400 to-yellow-300 flex items-center justify-center shadow-md">
                  <CheckIcon class="h-3 w-3 text-teal-900" />
                </div>
              </div>
              <p class="ml-3 text-slate-700">More Time for Your Family: Say goodbye to after-hours charting and the stress that follows you home.</p>
            </div>
            <div class="flex items-start">
              <div class="flex-shrink-0 mt-1">
                <div class="h-5 w-5 rounded-full bg-gradient-to-r from-yellow-400 to-yellow-300 flex items-center justify-center shadow-md">
                  <CheckIcon class="h-3 w-3 text-teal-900" />
                </div>
              </div>
              <p class="ml-3 text-slate-700">More Time for Clinical Practice: Be more present and focused during patient encounters.</p>
            </div>
            <div class="flex items-start">
              <div class="flex-shrink-0 mt-1">
                <div class="h-5 w-5 rounded-full bg-gradient-to-r from-yellow-400 to-yellow-300 flex items-center justify-center shadow-md">
                  <CheckIcon class="h-3 w-3 text-teal-900" />
                </div>
              </div>
              <p class="ml-3 text-slate-700">A Happier, More Stress-Free Life: Offload the tasks that lead to burnout and reclaim your joy in medicine.</p>
            </div>
          </div>
        </div>

        <!-- Right Card: How It Works -->
        <div class="bg-teal-900 rounded-3xl p-8 shadow-xl text-white transform hover:-translate-y-3 hover:shadow-2xl transition-all duration-500 animate-float-card-delay">
          <h3 class="text-xl font-bold text-yellow-400 mb-6">How It Works</h3>
          <div class="space-y-6">
            <div class="flex items-start">
              <div class="flex-shrink-0">
                <div class="h-10 w-10 rounded-full bg-gradient-to-r from-yellow-400 to-yellow-300 flex items-center justify-center text-teal-900 font-bold shadow-md">1</div>
              </div>
              <div class="ml-4">
                <h4 class="text-lg font-semibold">Sign Up</h4>
                <p class="mt-1 text-yellow-100">Register for your free trial and connect your EHR system.</p>
              </div>
            </div>
            <div class="flex items-start">
              <div class="flex-shrink-0">
                <div class="h-10 w-10 rounded-full bg-gradient-to-r from-yellow-400 to-yellow-300 flex items-center justify-center text-teal-900 font-bold shadow-md">2</div>
              </div>
              <div class="ml-4">
                <h4 class="text-lg font-semibold">Get Matched</h4>
                <p class="mt-1 text-yellow-100">We pair you with a physician scribe trained in your specialty.</p>
              </div>
            </div>
            <div class="flex items-start">
              <div class="flex-shrink-0">
                <div class="h-10 w-10 rounded-full bg-gradient-to-r from-yellow-400 to-yellow-300 flex items-center justify-center text-teal-900 font-bold shadow-md">3</div>
              </div>
              <div class="ml-4">
                <h4 class="text-lg font-semibold">Reclaim Your Time</h4>
                <p class="mt-1 text-yellow-100">Watch your administrative burden disappear while maintaining clinical accuracy.</p>
              </div>
            </div>
          </div>
          <div class="mt-8">
            <button 
              @click="navigateTo('/contact')" 
              class="w-full px-6 py-3 text-base font-medium rounded-full bg-gradient-to-r from-yellow-400 to-yellow-300 text-teal-900 hover:from-yellow-500 hover:to-yellow-400 shadow-lg hover:shadow-xl transition-all transform hover:scale-105"
            >
              Schedule a Demo
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { CheckIcon } from '@heroicons/vue/24/outline'
import { useRouter } from 'vue-router'

const router = useRouter()
const navigateTo = (path) => router.push(path)
</script>

<style scoped>
/* Floating animations for shapes */

</style>
