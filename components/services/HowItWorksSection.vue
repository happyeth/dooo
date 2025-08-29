<template>
  <section class="relative bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden py-20">
    <div class="relative z-10 max-w-7xl mx-auto px-6 lg:px-8">
      <div class="text-center mb-12">
        <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900">
          Our Comprehensive Services
        </h2>
        <div class="mt-4 h-1 w-20 bg-yellow-400 mx-auto rounded-full animate-pulse"></div>
        <p class="mt-6 text-slate-600 max-w-3xl mx-auto">
          Physician-trained assistants combined with AI technology to handle your administrative tasks.
        </p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div
          v-for="(service, i) in services"
          :key="i"
          class="card relative"
          :class="{ 'is-flipped': flipped[i] }"
          @click="toggleFlip(i)"
          @keydown.enter.space.prevent="toggleFlip(i)"
          tabindex="0"
          role="button"
          :aria-label="`Flip card: ${service.title}`"
        >
          <div class="card-inner">
            <!-- Front -->
            <div
              class="card-front rounded-xl shadow-lg p-8 flex flex-col items-center justify-center"
              :style="{ borderTop: '4px solid ' + service.color }"
            >
              <div class="mb-4 rounded-lg flex items-center justify-center h-12 w-12"
                   :style="{ background: service.iconBg }">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" :stroke="service.iconColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.6" :d="service.icon"/>
                </svg>
              </div>

              <h3 class="text-xl font-semibold text-slate-900 text-center">{{ service.title }}</h3>
            </div>

            <!-- Back -->
            <div class="card-back rounded-xl shadow-lg p-8 flex items-center justify-center text-center text-white"
                 :style="{ background: 'linear-gradient(135deg,' + service.color + ', #0ea5a3)' }">
              <p class="px-4 text-lg leading-relaxed">{{ service.description }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const services = [
  {
    title: 'Live Scribing',
    description: 'Real-time or asynchronous documentation with clinical accuracy for every patient encounter.',
    icon: 'M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z',
    color: '#0d9488',
    iconColor: '#075e54',
    iconBg: 'linear-gradient(180deg,#bbf7d0,#86efac)'
  },
  {
    title: 'Inbox Management',
    description: 'Handle messages, refill requests, and task triage efficiently with AI-assisted workflow.',
    icon: 'M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z',
    color: '#f59e0b',
    iconColor: '#92400e',
    iconBg: 'linear-gradient(180deg,#fff7ed,#fde68a)'
  },
  {
    title: 'Lab & Imaging Follow-Up',
    description: 'Clinical accuracy in managing and following up on test results promptly.',
    icon: 'M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z',
    color: '#0ea5a3',
    iconColor: '#064e47',
    iconBg: 'linear-gradient(180deg,#cffafe,#99f6e4)'
  },
  {
    title: 'AI Review & Proofing',
    description: 'Maximize accuracy and reduce liability with advanced AI technology.',
    icon: 'M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z',
    color: '#0d9488',
    iconColor: '#075e54',
    iconBg: 'linear-gradient(180deg,#bbf7d0,#86efac)'
  },
  {
    title: 'Documentation Support',
    description: 'Comprehensive assistance across all medical specialties.',
    icon: 'M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2',
    color: '#f59e0b',
    iconColor: '#92400e',
    iconBg: 'linear-gradient(180deg,#fff7ed,#fde68a)'
  },
  {
    title: 'Rapid Implementation',
    description: 'Go live in as little as 7 days with minimal disruption to your workflow.',
    icon: 'M13 10V3L4 14h7v7l9-11h-7z',
    color: '#0ea5a3',
    iconColor: '#064e47',
    iconBg: 'linear-gradient(180deg,#cffafe,#99f6e4)'
  }
]

// track flipped state for touch devices
const flipped = ref(services.map(() => false))

function toggleFlip(idx) {
  flipped.value[idx] = !flipped.value[idx]
}
</script>

<style scoped>
/* floating shapes */
@keyframes float-slow {
  0%,100% { transform: translateY(0); }
  50% { transform: translateY(-12px); }
}
.animate-float-slow { animation: float-slow 8s ease-in-out infinite; }
.delay-5000 { animation-delay: 5s; }

/* card flip layout */
.card {
  perspective: 1000px;
  cursor: pointer;
  outline: none;
}
.card-inner {
  position: relative;
  width: 100%;
  min-height: 16rem; /* matches h-64 */
  transform-style: preserve-3d;
  transition: transform 0.75s cubic-bezier(.2,.9,.2,1);
}
/* flip on hover for pointer devices */
.card:hover .card-inner { transform: rotateY(180deg); }

/* flipped via click/touch */
.card.is-flipped .card-inner { transform: rotateY(180deg); }

/* front/back faces */
.card-front,
.card-back {
  position: absolute;
  inset: 0;
  -webkit-backface-visibility: hidden;
  backface-visibility: hidden;
  -webkit-transform-style: preserve-3d;
  transform-style: preserve-3d;
}

/* back face rotated */
.card-back {
  transform: rotateY(180deg);
}

/* small responsive polish */
@media (hover: none) {
  /* disable hover flipping on touch devices to avoid accidental flips */
  .card:hover .card-inner { transform: none; }
}

/* subtle entrance */
.card { transition: transform .3s ease, box-shadow .3s ease; }
.card:hover { transform: translateY(-6px); box-shadow: 0 18px 40px rgba(6,95,70,0.08); }

/* glowing text helper (if you use it elsewhere) */
@keyframes textGlow {
  0%,100% { text-shadow: 0 0 6px rgba(13,148,136,0.45), 0 0 14px rgba(34,197,94,0.35); }
  50% { text-shadow: 0 0 12px rgba(13,148,136,0.8), 0 0 24px rgba(34,197,94,0.6); }
}
.animate-text-glow { animation: textGlow 2.5s infinite ease-in-out; }
</style>