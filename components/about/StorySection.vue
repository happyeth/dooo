<template>
  <section class="relative bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden">
    <!-- Decorative background shapes -->
    <div class="absolute top-0 left-0 w-64 h-64 bg-teal-200/30 rounded-full blur-3xl -translate-x-1/2 -translate-y-1/2"></div>
   

    <!-- Content -->
    <div class="relative z-10 max-w-7xl mx-auto px-6 lg:px-8 py-20 md:py-2">
      <div class="lg:flex lg:items-center lg:gap-12">
        <!-- Image -->
        <div class="lg:w-1/2 mb-12 lg:mb-0 relative rounded-2xl overflow-hidden shadow-xl">
          <img
            src="https://images.unsplash.com/photo-1581056771107-24ca5f033842?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80"
            alt="Doctors collaborating"
            class="rounded-2xl w-full h-auto object-cover"
          />
        </div>

        <!-- Text content -->
        <div class="lg:w-1/2 text-slate-800">
          <h2 class="text-3xl md:text-4xl font-extrabold mb-6">
            Our <span class="bg-clip-text text-transparent bg-gradient-to-r from-teal-600 to-green-500 animate-text-glow">Story</span>
          </h2>
          <div class="h-1 w-20 bg-yellow-500 mb-8"></div>
          <p class="text-lg text-slate-600 mb-6">
            Doc2Doc was founded by physicians who experienced firsthand the crushing administrative burden of modern medical practice. After years of frustration with inefficient documentation systems and the limitations of non-clinical scribes, we set out to create a better solution.
          </p>
          <p class="text-lg text-slate-600 mb-6">
            Our mission is simple: to give physicians back the time they need to focus on what matters most — patient care. We combine physician expertise with cutting-edge technology to deliver unparalleled medical scribing services.
          </p>
          <p class="text-lg text-slate-600">
            Today, we serve practices across multiple specialties, helping dozens of physicians reclaim 10+ hours per week and rediscover their joy in medicine.
          </p>
        </div>
      </div>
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
</style>
