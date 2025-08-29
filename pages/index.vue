<template>
  <div class="bg-white">
    <HomeWelcomeSection class="animate-section fade-in" />
    <HomePitchSection class="animate-section slide-left" />
    <HomeProblemSection class="animate-section slide-right" />
    <Burntout class="animate-section fade-in-up" />
    <HomeSolutionSection class="animate-section scale-in" />
    <HomeCtaSection class="animate-section fade-in" />
  </div>
</template>

<script setup>
// Import components
import HomeWelcomeSection from '@/components/home/WelcomeSection.vue'
import HomePitchSection from '@/components/home/PitchSection.vue'
import HomeProblemSection from '@/components/home/ProblemSection.vue'
import HomeSolutionSection from '@/components/home/SolutionSection.vue'
import HomeCtaSection from '@/components/home/CtaSection.vue'
import Burntout from '@/components/home/Burntout.vue'

// Register Chart.js globally (if not already done in a plugin)
import { Chart as ChartJS, Title, Tooltip, Legend, BarElement, ArcElement, CategoryScale, LinearScale } from 'chart.js'
ChartJS.register(Title, Tooltip, Legend, BarElement, ArcElement, CategoryScale, LinearScale)

import { onMounted } from 'vue'

onMounted(() => {
  const sections = document.querySelectorAll('.animate-section');
  const observer = new IntersectionObserver(entries => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        observer.unobserve(entry.target); // Trigger animation only once
      }
    });
  }, { threshold: 0.1 });

  sections.forEach(section => {
    observer.observe(section);
  });
})
</script>

<style>
/* Animation styles */
.animate-section {
  opacity: 0;
  transition: all 1s ease-in-out;
}

.animate-section.visible {
  opacity: 1;
}

.slide-left {
  transform: translateX(-50px);
}

.slide-left.visible {
  transform: translateX(0);
}

.slide-right {
  transform: translateX(50px);
}

.slide-right.visible {
  transform: translateX(0);
}

.fade-in-up {
  transform: translateY(50px);
}

.fade-in-up.visible {
  transform: translateY(0);
}

.scale-in {
  transform: scale(0.8);
}

.scale-in.visible {
  transform: scale(1);
}

.fade-in {
  /* Just opacity for simple fade */
}
</style>