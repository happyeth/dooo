<template>
  <section class="relative bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden py-20">
    <!-- Decorative floating shapes -->
    <div class="relative z-10 max-w-7xl mx-auto px-6 lg:px-8">
      <div class="text-center mb-12">
        <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900">
          Our Values
        </h2>
        <div class="mt-4 h-1 w-20 bg-yellow-400 mx-auto rounded-full animate-pulse"></div>
        <p class="mt-6 text-slate-600 max-w-3xl mx-auto">
          Principles that guide Doc2Doc — built by clinicians, for clinicians.
        </p>
      </div>

      <div class="grid md:grid-cols-3 gap-8">
        <div
          v-for="(value, i) in values"
          :key="i"
          class="card relative"
          :class="{ 'is-flipped': flipped[i] }"
          @click="toggleFlip(i)"
          @keydown.enter.space.prevent="toggleFlip(i)"
          tabindex="0"
          role="button"
          :aria-label="`Flip card: ${value.title}`"
        >
          <div class="card-inner">
            <!-- Front -->
            <div
              class="card-front rounded-xl shadow-lg p-8 flex flex-col items-center justify-center"
              :style="{ borderTop: '4px solid ' + value.color }"
            >
              <div class="mb-4 rounded-lg flex items-center justify-center h-12 w-12"
                   :style="{ background: value.iconBg }">
                <!-- inline svg icons by type -->
                <svg v-if="value.icon === 'physician'" xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" fill="none" viewBox="0 0 24 24" stroke="currentColor" :stroke="value.iconColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.6" d="M12 12a4 4 0 100-8 4 4 0 000 8zm0 2c-4 0-8 2-8 6h16c0-4-4-6-8-6z"/>
                </svg>

                <svg v-else-if="value.icon === 'innovation'" xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" viewBox="0 0 24 24" :fill="value.iconColor">
                  <path d="M12 2l1.9 4.6L18 8l-4 2 1 4-4-2-4 2 1-4-4-2 4.1-.9z"/>
                </svg>

                <svg v-else xmlns="http://www.w3.org/2000/svg" class="h-6 w-6" viewBox="0 0 24 24" :fill="value.iconColor">
                  <path d="M12 21s-7-4.35-9-6.27A5.5 5.5 0 018 4.5 5.5 5.5 0 0116 4.5c1.9 0 3.63 1.1 4.87 2.73C19 16.65 12 21 12 21z"/>
                </svg>
              </div>

              <h3 class="text-xl font-semibold text-slate-900 text-center">{{ value.title }}</h3>
            </div>

            <!-- Back -->
            <div class="card-back rounded-xl shadow-lg p-8 flex items-center justify-center text-center text-white"
                 :style="{ background: 'linear-gradient(135deg,' + value.color + ', #0ea5a3)' }">
              <p class="px-4 text-lg leading-relaxed">{{ value.description }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const values = [
  {
    title: 'Physician-First',
    description: 'Everything we do is designed by physicians to solve real clinical workflow challenges.',
    icon: 'physician',
    color: '#0d9488',
    iconColor: '#075e54',
    iconBg: 'linear-gradient(180deg,#bbf7d0,#86efac)'
  },
  {
    title: 'Innovation',
    description: 'We constantly evolve our services to meet the changing needs of modern medicine.',
    icon: 'innovation',
    color: '#f59e0b',
    iconColor: '#92400e',
    iconBg: 'linear-gradient(180deg,#fff7ed,#fde68a)'
  },
  {
    title: 'Patient-Centered',
    description: 'By supporting physicians, we ultimately improve care for every patient.',
    icon: 'patient',
    color: '#0ea5a3',
    iconColor: '#064e47',
    iconBg: 'linear-gradient(180deg,#cffafe,#99f6e4)'
  }
]

// track flipped state for touch devices
const flipped = ref(values.map(() => false))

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
