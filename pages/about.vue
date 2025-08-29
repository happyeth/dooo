<template>
  <div class="bg-white">
    <AboutHeroSection class="animate-section fade-in" />
    <AboutValuesSection class="animate-section slide-left" />
    <AboutStorySection class="animate-section slide-right" />
    <AboutTeamSection class="animate-section fade-in-up" />
    <AboutCtaSection class="animate-section scale-in" />
  </div>
</template>

<script>
import AboutHeroSection from '@/components/about/HeroSection.vue'
import AboutStorySection from '@/components/about/StorySection.vue'
import AboutValuesSection from '@/components/about/ValuesSection.vue'
import AboutTeamSection from '@/components/about/TeamSection.vue'
import AboutCtaSection from '@/components/about/AboutCtaSection.vue'

export default {
  name: 'AboutPage',
  components: {
    AboutHeroSection,
    AboutStorySection,
    AboutValuesSection,
    AboutTeamSection,
    AboutCtaSection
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
.bg-blue-100 {
  background-color: #dbeafe;
}
.text-blue-900 {
  color: #1e3a8a;
}
.text-blue-100 {
  color: #dbeafe;
}
.bg-yellow-400 {
  background-color: #facc15;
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