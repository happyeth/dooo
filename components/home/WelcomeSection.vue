<template>
  <section class="relative min-h-screen overflow-hidden">
    <!-- Background images container with 20+ floating images -->
    <div class="absolute inset-0 overflow-hidden">
      <!-- Grid of floating images -->
      <div v-for="(image, index) in images" :key="index" 
           :class="`absolute rounded-xl overflow-hidden shadow-xl transform ${image.rotation} ${image.animation}`"
           :style="`width: ${image.width}; height: ${image.height}; top: ${image.top}; left: ${image.left}; opacity: ${image.opacity};`">
        <img 
          :src="image.url" 
          :alt="image.alt"
          class="w-full h-full object-cover"
        />
      </div>
      
      <!-- Overlay gradient to improve text readability -->
      <div class="absolute inset-0 bg-gradient-to-b from-teal-50/80 via-white/60 to-green-50/80"></div>
    </div>

    <!-- Decorative background shapes -->
    <div class="absolute top-0 left-0 w-64 h-64 bg-teal-200/30 rounded-full blur-3xl -translate-x-1/2 -translate-y-1/2"></div>
    <div class="absolute bottom-0 right-0 w-80 h-80 bg-green-300/30 rounded-full blur-3xl translate-x-1/3 translate-y-1/3"></div>

    <!-- Content -->
    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 md:py-60 text-center">
      <h1 class="text-4xl md:text-6xl font-extrabold tracking-tight text-slate-900">
        Welcome to 
        <span class="bg-clip-text text-transparent bg-gradient-to-r from-teal-600 to-green-500 animate-text-glow">
          Doc2Doc
        </span>
      </h1>

      <p class="mt-6 max-w-2xl mx-auto text-lg md:text-xl text-slate-600">
        Physician-powered remote clinical assistants who handle your notes, inbox, 
        and follow-ups — so you can focus on what matters most: <span class="font-semibold text-teal-600">patient care</span>.
      </p>

      <!-- CTA buttons -->
      <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center">
        <NuxtLink
          to="/contact"
          class="px-8 py-3 rounded-full text-lg font-semibold text-white bg-gradient-to-r from-teal-600 to-green-500 hover:from-teal-700 hover:to-green-600 transition-all duration-300 shadow-lg hover:shadow-xl transform hover:scale-105"
        >
          Book a Demo
        </NuxtLink>
        <NuxtLink
          to="/about"
          class="px-8 py-3 rounded-full text-lg font-semibold text-teal-700 border-2 border-teal-500 hover:bg-teal-50 transition-all duration-300"
        >
          Learn More
        </NuxtLink>
      </div>
    </div>

    <!-- Wave SVG divider -->
    <div class="absolute bottom-0 left-0 w-full overflow-hidden leading-[0] rotate-180">
      <svg class="relative block w-[calc(100%+1.3px)] h-20" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 120" preserveAspectRatio="none">
        <path
          d="M321.39,56.24c58-10.79,114.44-30.13,172-41.86
          C565,3,623.92-1.86,684.71.48c60.5,2.3,119.37,13.24,178,22.56
          52,8.15,104,15.28,158,14.6,54.05-.69,108.13-9.46,161.29-20.52
          V120H0V27.35A600.21,600.21,0,0,1,321.39,56.24Z"
          fill="url(#waveGradient)"
        ></path>
        <defs>
          <linearGradient id="waveGradient" x1="0" x2="1" y1="0" y2="0">
            <stop offset="0%" stop-color="#0d9488" />
            <stop offset="100%" stop-color="#22c55e" />
          </linearGradient>
        </defs>
      </svg>
    </div>
  </section>
</template>

<script setup>
// Array of 20+ healthcare-related Unsplash images
const images = [
  { url: 'https://images.unsplash.com/photo-1559757148-5c350d0d3c56?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Medical professionals collaborating', 
    width: '18vw', height: '12vw', top: '5%', left: '5%', 
    rotation: 'rotate(6deg)', animation: 'animate-float-slow', opacity: 0.8 },
  { url: 'https://images.unsplash.com/photo-1532938911079-1b06ac7ceec7?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Doctor using digital tablet', 
    width: '16vw', height: '10vw', top: '15%', left: '25%', 
    rotation: 'rotate(-3deg)', animation: 'animate-float-medium', opacity: 0.7 },
  { url: 'https://images.unsplash.com/photo-1586773860418-d37222d8fce3?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Medical team discussion', 
    width: '15vw', height: '11vw', top: '75%', left: '10%', 
    rotation: 'rotate(2deg)', animation: 'animate-float-slower', opacity: 0.75 },
  
  
  { url: 'https://images.unsplash.com/photo-1579684385127-1ef15d508118?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Doctor reviewing charts', 
    width: '17vw', height: '11vw', top: '30%', left: '10%', 
    rotation: 'rotate(-2deg)', animation: 'animate-float-slower', opacity: 0.7 },
  { url: 'https://images.unsplash.com/photo-1599045118108-bf9954418b76?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Medical consultation', 
    width: '15vw', height: '10vw', top: '50%', left: '15%', 
    rotation: 'rotate(5deg)', animation: 'animate-float-medium', opacity: 0.75 },
  { url: 'https://images.unsplash.com/photo-1580273916550-e323be2ae537?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Healthcare technology', 
    width: '16vw', height: '12vw', top: '25%', left: '80%', 
    rotation: 'rotate(-4deg)', animation: 'animate-float-slow', opacity: 0.7 },

  { url: 'https://images.unsplash.com/photo-1551601651-2a8555f1a136?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Virtual healthcare', 
    width: '14vw', height: '9vw', top: '5%', left: '45%', 
    rotation: 'rotate(-5deg)', animation: 'animate-float-medium', opacity: 0.65 },
  { url: 'https://images.unsplash.com/photo-1576091160550-2173dba999ef?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Medical team working', 
    width: '16vw', height: '10vw', top: '80%', left: '35%', 
    rotation: 'rotate(2deg)', animation: 'animate-float-slow', opacity: 0.75 },
  { url: 'https://images.unsplash.com/photo-1594824476967-48c8b964273f?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Doctor with stethoscope', 
    width: '15vw', height: '12vw', top: '40%', left: '70%', 
    rotation: 'rotate(-3deg)', animation: 'animate-float-slower', opacity: 0.7 },
  { url: 'https://images.unsplash.com/photo-1584308666744-24d5c474f2ae?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Medical professionals collaborating', 
    width: '17vw', height: '11vw', top: '20%', left: '30%', 
    rotation: 'rotate(4deg)', animation: 'animate-float-medium', opacity: 0.8 },
  { url: 'https://images.unsplash.com/photo-1551601651-2a8555f1a136?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Telemedicine concept', 
    width: '14vw', height: '10vw', top: '65%', left: '60%', 
    rotation: 'rotate(-2deg)', animation: 'animate-float-slow', opacity: 0.65 },
  { url: 'https://images.unsplash.com/photo-1576671414121-aa0eb2696aca?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Medical team meeting', 
    width: '16vw', height: '12vw', top: '35%', left: '55%', 
    rotation: 'rotate(5deg)', animation: 'animate-float-slower', opacity: 0.75 },
  { url: 'https://images.unsplash.com/photo-1594824476967-48c8b964273f?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Healthcare professional', 
    width: '15vw', height: '11vw', top: '55%', left: '25%', 
    rotation: 'rotate(-4deg)', animation: 'animate-float-medium', opacity: 0.7 },
  { url: 'https://images.unsplash.com/photo-1584308666744-24d5c474f2ae?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Medical team collaboration', 
    width: '17vw', height: '12vw', top: '45%', left: '85%', 
    rotation: 'rotate(3deg)', animation: 'animate-float-slow', opacity: 0.8 },
  { url: 'https://images.unsplash.com/photo-1579684385127-1ef15d508118?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Doctor reviewing medical records', 
    width: '14vw', height: '10vw', top: '75%', left: '45%', 
    rotation: 'rotate(-5deg)', animation: 'animate-float-slower', opacity: 0.65 },
  { url: 'https://images.unsplash.com/photo-1599045118108-bf9954418b76?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Medical consultation', 
    width: '16vw', height: '11vw', top: '15%', left: '85%', 
    rotation: 'rotate(2deg)', animation: 'animate-float-medium', opacity: 0.75 },
  { url: 'https://images.unsplash.com/photo-1580273916550-e323be2ae537?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Medical technology', 
    width: '15vw', height: '10vw', top: '85%', left: '20%', 
    rotation: 'rotate(-3deg)', animation: 'animate-float-slow', opacity: 0.7 },

  { url: 'https://images.unsplash.com/photo-1551601651-2a8555f1a136?ixlib=rb-4.0.3&auto=format&fit=crop&w=600&q=80', 
    alt: 'Digital healthcare', 
    width: '14vw', height: '9vw', top: '25%', left: '60%', 
    rotation: 'rotate(-2deg)', animation: 'animate-float-medium', opacity: 0.65 }
]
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

@keyframes float-slow {
  0%, 100% {
    transform: translateY(0) rotate(var(--rotation, 0deg));
  }
  50% {
    transform: translateY(-20px) rotate(var(--rotation, 0deg));
  }
}
@keyframes float-medium {
  0%, 100% {
    transform: translateY(0) rotate(var(--rotation, 0deg));
  }
  50% {
    transform: translateY(-15px) rotate(var(--rotation, 0deg));
  }
}
@keyframes float-slower {
  0%, 100% {
    transform: translateY(0) rotate(var(--rotation, 0deg));
  }
  50% {
    transform: translateY(-10px) rotate(var(--rotation, 0deg));
  }
}
.animate-float-slow {
  animation: float-slow 8s infinite ease-in-out;
}
.animate-float-medium {
  animation: float-medium 6s infinite ease-in-out;
}
.animate-float-slower {
  animation: float-slower 10s infinite ease-in-out;
}

/* Responsive adjustments */
@media (max-width: 768px) {
  .absolute.rounded-xl {
    width: 25vw !important;
    height: 18vw !important;
    opacity: 0.6 !important;
  }
}

@media (max-width: 480px) {
  .absolute.rounded-xl {
    width: 30vw !important;
    height: 22vw !important;
    opacity: 0.5 !important;
  }
}
</style>