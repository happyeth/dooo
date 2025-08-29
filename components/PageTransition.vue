<template>
  <Transition name="page-fade">
    <div v-if="isLoading" class="page-loader">
      <div class="loader-content">
        <!-- Animated SVG logo / glowing spinner -->
        <svg class="spinner" viewBox="0 0 50 50">
          <circle class="path" cx="25" cy="25" r="20" fill="none" stroke-width="5"></circle>
        </svg>
        <div class="text">Loading...</div>
      </div>
    </div>
  </Transition>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const isLoading = ref(false)
const router = useRouter()

router.beforeEach(() => {
  isLoading.value = true
})

router.afterEach(() => {
  setTimeout(() => {
    isLoading.value = false
  }, 500) // Matches animation timing for smooth fade
})
</script>

<style scoped>
/* Fullscreen loader overlay */
.page-loader {
  position: fixed;
  inset: 0;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(5px);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 9999;
}

/* Loader content styling */
.loader-content {
  text-align: center;
  animation: float 2s ease-in-out infinite;
}

.spinner {
  width: 60px;
  height: 60px;
  margin-bottom: 1rem;
  animation: rotate 2s linear infinite;
}

.spinner .path {
  stroke: #16a34a; /* Green from doc2doc.health theme */
  stroke-linecap: round;
  animation: dash 1.5s ease-in-out infinite, glow 2s ease-in-out infinite alternate;
}

/* Loader text */
.text {
  color: #059669; /* Teal/green theme */
  font-weight: 600;
  letter-spacing: 0.05em;
  font-size: 1.1rem;
  text-shadow: 0 0 5px rgba(5,150,105,0.5);
}

/* Animations */
@keyframes rotate {
  100% { transform: rotate(360deg); }
}

@keyframes dash {
  0% { stroke-dasharray: 1, 150; stroke-dashoffset: 0; }
  50% { stroke-dasharray: 90, 150; stroke-dashoffset: -35; }
  100% { stroke-dasharray: 90, 150; stroke-dashoffset: -124; }
}

@keyframes glow {
  0% { stroke: #16a34a; }
  50% { stroke: #22c55e; }
  100% { stroke: #16a34a; }
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

/* Page fade transition */
.page-fade-enter-active, .page-fade-leave-active {
  transition: opacity 0.5s ease, transform 0.5s ease;
}
.page-fade-enter-from, .page-fade-leave-to {
  opacity: 0;
  transform: translateY(20px);
}
</style>
