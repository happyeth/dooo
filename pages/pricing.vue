<template>
  <div class="bg-white">
    <PricingHeroSection class="animate-section fade-in" />
    <PricingCards class="animate-section slide-left" />
    <BenefitsSection class="animate-section slide-right" />
    <PricingCustomSolutions class="animate-section fade-in-up" />
    <PricingFinalCTA class="animate-section scale-in" />
  </div>
</template>

<script setup>
// Import all pricing components
import PricingHeroSection from '@/components/pricing/HeroSection.vue'
import PricingCards from '@/components/pricing/PricingCards.vue'
import PricingCustomSolutions from '@/components/pricing/CustomSolutions.vue'
import PricingFinalCTA from '@/components/pricing/FinalCTA.vue'
import BenefitsSection from '@/components/services/BenefitsSection.vue'

// Set page metadata
useHead({
  title: 'Pricing - Doc2Doc',
  meta: [
    {
      name: 'description',
      content: 'Exclusive pricing for our founding partners. Get 50% off our medical scribe services.'
    }
  ]
})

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