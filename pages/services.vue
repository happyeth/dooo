<template>
  <div class="bg-white">
    <ServicesHeroSection class="animate-section fade-in" />
    <ServicesValueProposition class="animate-section slide-left" />
    <HowItWorksSection class="animate-section slide-right" />
    <ServicesSection class="animate-section fade-in-up" />
    <BenefitsSection class="animate-section scale-in" />
    <ServicesCtaSection class="animate-section fade-in" />
  </div>
</template>

<script>
import ServicesHeroSection from '@/components/services/HeroSection.vue'
import ServicesValueProposition from '@/components/services/ValueProposition.vue'
import ServicesSection from '@/components/services/ServicesSection.vue'
import BenefitsSection from '@/components/services/BenefitsSection.vue'
import HowItWorksSection from '@/components/services/HowItWorksSection.vue'
import ServicesCtaSection from '@/components/services/ServicesCtaSection.vue'

export default {
  name: 'ServicesPage',
  components: {
    ServicesHeroSection,
    ServicesValueProposition,
    ServicesSection,
    BenefitsSection,
    HowItWorksSection,
    ServicesCtaSection
  },
  mounted() {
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
  }
}
</script>

<style>
.bg-blue-900 {
  background-color: #1e3a8a;
}
.bg-blue-800 {
  background-color: #1e40af;
}
.bg-blue-50 {
  background-color: #eff6ff;
}
.text-blue-900 {
  color: #1e3a8a;
}
.text-blue-100 {
  color: #dbeafe;
}
.text-blue-300 {
  color: #93c5fd;
}
.bg-yellow-400 {
  background-color: #facc15;
}
.bg-yellow-100 {
  background-color: #fef9c3;
}
.text-yellow-400 {
  color: #facc15;
}
.text-yellow-600 {
  color: #ca8a04;
}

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