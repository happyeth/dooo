<template>
  <section class="py-20 bg-gradient-to-br from-teal-50 via-white to-green-50 relative overflow-hidden">
    <!-- Decorative circles -->
    <div class="absolute top-10 left-10 w-32 h-32 bg-teal-200/30 rounded-full blur-3xl"></div>
    <div class="absolute bottom-0 right-0 w-40 h-40 bg-green-300/30 rounded-full blur-3xl"></div>

    <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="lg:flex lg:items-center lg:justify-between gap-12">
        <!-- Text Content -->
        <div class="lg:w-1/2">
          <h2 class="text-4xl font-extrabold text-slate-900 sm:text-5xl leading-tight">
            Are you spending your evenings catching up on charting 
            <span class="bg-clip-text text-transparent bg-gradient-to-r from-teal-600 to-green-500">instead of with your family?</span>
          </h2>
          <p class="mt-6 text-lg text-slate-600">
            Our team of <span class="font-semibold text-teal-600">physician scribes</span> provides a physician’s eye to your administrative tasks, ensuring clinical accuracy and saving you hours each week. 
            Unlike a typical MA or AI, our scribes are trained to understand exactly what matters — and what doesn’t.
          </p>
          <div class="mt-8">
            <NuxtLink 
              to="/contact" 
              class="px-8 py-3 text-lg font-semibold rounded-full text-white bg-gradient-to-r from-teal-600 to-green-500 hover:from-teal-700 hover:to-green-600 shadow-lg hover:shadow-xl transform hover:scale-105 transition-all duration-300"
            >
              Start Free Trial
            </NuxtLink>
          </div>
        </div>

        <!-- Visual Card -->
        <div class="mt-12 lg:mt-0 lg:w-1/2">
          <div class="bg-white rounded-3xl p-8 shadow-xl border border-teal-100 hover:shadow-2xl transition-shadow duration-300">
            <!-- Placeholder Animation / Image -->
            <div class="relative aspect-w-16 aspect-h-9 overflow-hidden rounded-xl bg-gradient-to-r from-blue-100 to-blue-200 flex items-center justify-center">
              <span class="text-blue-800 text-lg font-medium">[Physician working late animation]</span>
            </div>
            <!-- Testimonial -->
            <div class="mt-6 text-center">
              <p class="text-slate-900 font-medium text-lg italic">
                "Doc2Doc gave me back 12 hours a week with my family."
              </p>
              <p class="text-sm text-slate-500 mt-2">— Dr. Sarah Johnson, Internal Medicine</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
</script>
