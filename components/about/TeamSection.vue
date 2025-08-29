<template>
  <section class="relative bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden py-2">
    <!-- Floating shapes -->
    <div class="relative z-10 max-w-7xl mx-auto px-6 lg:px-8">
      <!-- Heading -->
      <div class="text-center mb-16">
        <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900">Our Leadership</h2>
        <div class="h-1 w-20 bg-yellow-400 mx-auto rounded-full mt-4 animate-pulse"></div>
        <p class="mt-6 text-slate-600 max-w-2xl mx-auto">
          Meet the physician leaders driving innovation at Doc2Doc.
        </p>
      </div>

      <!-- Cards -->
      <div class="grid md:grid-cols-2 gap-10 max-w-4xl mx-auto">
        <div
          v-for="(leader, i) in leaders"
          :key="i"
          class="group relative bg-white rounded-2xl overflow-hidden shadow-lg hover:shadow-2xl transition-all duration-500 cursor-pointer transform hover:scale-105"
        >
          <!-- Image -->
          <div class="relative w-full h-64 overflow-hidden">
            <img
              :src="leader.image"
              :alt="leader.name"
              class="w-full h-full object-cover transform group-hover:scale-110 group-hover:blur-0 blur-sm transition-all duration-700 ease-out"
            />
            <!-- Overlay details on hover -->
            <div class="absolute inset-0 bg-black/40 opacity-0 group-hover:opacity-100 transition-opacity duration-500 flex items-center justify-center">
              <p class="text-white text-center px-4">{{ leader.detail }}</p>
            </div>
          </div>

          <!-- Content -->
          <div class="p-6 text-center">
            <h3 class="text-lg font-semibold text-slate-900">{{ leader.name }}</h3>
            <p class="text-sm text-yellow-600 mb-2">{{ leader.role }}</p>
            <p class="text-sm text-slate-500">{{ leader.bio }}</p>

            <!-- Social -->
            <div class="mt-4 flex justify-center space-x-4">
              <a v-for="(icon, idx) in leader.social" :key="idx" :href="icon.href" target="_blank" rel="noopener"
                 class="text-slate-400 hover:text-yellow-500 transition-colors">
                <component :is="icon.svg" class="w-5 h-5" />
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { h } from 'vue'

const leaders = [
  {
    name: 'Dr. Abel Elias',
    role: 'Founder & CEO',
    bio: 'Physician entrepreneur leading innovation in healthcare technology.',
    detail: 'Passionate about improving physician workflows and patient care outcomes.',
    image: 'https://images.unsplash.com/photo-1622253695004-009c83a2dfb3?auto=format&fit=crop&w=800&q=80',
    social: [
      {
        href: '#',
        svg: {
          render() {
            return h('svg', { xmlns: "http://www.w3.org/2000/svg", fill: "currentColor", viewBox: "0 0 24 24" },
              h('path', { d: "M20.5 2h-17A1.5 1.5 0 002 3.5v17A1.5 1.5 0 003.5 22h17a1.5 1.5 0 001.5-1.5v-17A1.5 1.5 0 0020.5 2zM8 19H5v-9h3zM6.5 8.25A1.75 1.75 0 118.3 6.5a1.78 1.78 0 01-1.8 1.75zM19 19h-3v-4.74c0-1.42-.6-1.93-1.38-1.93A1.74 1.74 0 0013 14.19V19h-3v-9h2.9v1.3a3.11 3.11 0 012.7-1.4c1.55 0 3.36.86 3.36 3.66z" })
            )
          }
        }
      }
    ]
  },
  {
    name: 'Dr. Edilawit',
    role: 'Medical Director',
    bio: 'Talented physician overseeing clinical operations and patient care.',
    detail: 'Dedicated to advancing quality standards and supporting medical teams.',
    image: 'https://images.unsplash.com/photo-1550831107-1553da8c8464?auto=format&fit=crop&w=800&q=80',
    social: [
      {
        href: '#',
        svg: {
          render() {
            return h('svg', { xmlns: "http://www.w3.org/2000/svg", fill: "currentColor", viewBox: "0 0 24 24" },
              h('path', { d: "M20.5 2h-17A1.5 1.5 0 002 3.5v17A1.5 1.5 0 003.5 22h17a1.5 1.5 0 001.5-1.5v-17A1.5 1.5 0 0020.5 2zM8 19H5v-9h3zM6.5 8.25A1.75 1.75 0 118.3 6.5a1.78 1.78 0 01-1.8 1.75zM19 19h-3v-4.74c0-1.42-.6-1.93-1.38-1.93A1.74 1.74 0 0013 14.19V19h-3v-9h2.9v1.3a3.11 3.11 0 012.7-1.4c1.55 0 3.36.86 3.36 3.66z" })
            )
          }
        }
      }
    ]
  }
]
</script>

<style scoped>
@keyframes float-slow {
  0%,100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}
.animate-float-slow {
  animation: float-slow 10s ease-in-out infinite;
}
.delay-4000 {
  animation-delay: 4s;
}
</style>
