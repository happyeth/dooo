<template>
  <section class="relative bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden">
    <!-- Decorative background shapes -->
    <!-- Content -->
    <div class="relative z-10 max-w-7xl mx-auto px-6 lg:px-8 text-center">
      <div class="mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">
          What We Do: 
          <span class="bg-clip-text text-transparent bg-gradient-to-r from-teal-600 to-green-500 animate-text-glow">
            Charting & Inbox Management
          </span>
        </h2>
        <p class="text-lg md:text-xl text-slate-600 max-w-4xl mx-auto">
          <span class="font-semibold text-teal-600">doc2doc.health</span> is your dedicated physician scribe service, built by physicians for physicians. We seamlessly handle the administrative tasks that slow you down, allowing you to reclaim your time and focus on patient care.
        </p>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ServicesValueProposition'
}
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
