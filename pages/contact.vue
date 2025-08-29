<template>
  <div class="bg-white">

    <!-- Hero Section -->
    <section class="relative bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden animate-section fade-in">
      <!-- Floating decorative circles -->
      <div class="absolute top-0 left-0 w-64 h-64 bg-teal-200/30 rounded-full blur-3xl -translate-x-1/2 -translate-y-1/2 animate-pulse-slow"></div>
      <div class="absolute bottom-0 right-0 w-80 h-80 bg-green-200/30 rounded-full blur-3xl translate-x-1/3 translate-y-1/3 animate-pulse-slow delay-1000"></div>

      <div class="relative max-w-7xl mx-auto px-6 py-24 sm:py-32 lg:px-8 text-center">
        <div class="flex items-center justify-center mb-6">
          <span class="text-2xl font-bold text-green-600">doc2doc.health</span>
          <span class="ml-3 px-3 py-1 rounded-full bg-green-900/20 text-green-500 text-xs font-medium">Physician-Led</span>
        </div>
        <h1 class="text-4xl font-extrabold tracking-tight sm:text-5xl lg:text-6xl mb-6">
          <span class="block">Let's Transform</span>
          <span class="block bg-clip-text text-transparent bg-gradient-to-r from-teal-600 to-green-500 animate-text-glow">
            Your Documentation
          </span>
        </h1>
        <p class="text-xl text-slate-700 max-w-3xl mx-auto">
          Reach out to learn how our physician-led virtual scribes can save you hours each week.
        </p>

        <!-- CTA buttons -->
        <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center">
          <button class="px-8 py-3 rounded-full text-lg font-semibold text-white bg-gradient-to-r from-teal-600 to-green-500 hover:from-teal-700 hover:to-green-600 shadow-lg hover:shadow-xl transform hover:scale-105 transition-all duration-300">
            Get Started
          </button>
          <button class="px-8 py-3 rounded-full text-lg font-semibold text-teal-700 border-2 border-teal-500 hover:bg-teal-50 transition-all duration-300">
            Learn More
          </button>
        </div>
      </div>
    </section>

    <!-- Contact Form Section -->
    <section class="py-20 bg-green-50 animate-section slide-left">
      <div class="max-w-7xl mx-auto px-6 lg:px-8">
        <div class="lg:grid lg:grid-cols-2 lg:gap-16">

          <!-- Contact Form Card -->
          <div class="mb-16 lg:mb-0">
            <div class="bg-white p-8 rounded-2xl shadow-xl border border-green-100 transform hover:scale-105 transition-transform duration-300">
              <h2 class="text-2xl font-bold text-teal-900 mb-6 flex items-center">
                <ChatBubbleLeftRightIcon class="h-8 w-8 text-green-500 mr-3" />
                Send us a message
              </h2>
              <form class="space-y-6">
                <div class="grid grid-cols-1 gap-6 sm:grid-cols-2">
                  <div>
                    <label for="first-name" class="block text-sm font-medium text-slate-700">First name</label>
                    <input type="text" id="first-name" class="mt-1 block w-full rounded-lg border-green-200 shadow-sm focus:border-green-500 focus:ring-green-500 py-3 px-4 border" />
                  </div>
                  <div>
                    <label for="last-name" class="block text-sm font-medium text-slate-700">Last name</label>
                    <input type="text" id="last-name" class="mt-1 block w-full rounded-lg border-green-200 shadow-sm focus:border-green-500 focus:ring-green-500 py-3 px-4 border" />
                  </div>
                </div>

                <div>
                  <label for="email" class="block text-sm font-medium text-slate-700">Email</label>
                  <input type="email" id="email" class="mt-1 block w-full rounded-lg border-green-200 shadow-sm focus:border-green-500 focus:ring-green-500 py-3 px-4 border" />
                </div>

                <div>
                  <label for="practice-type" class="block text-sm font-medium text-slate-700">Specialty</label>
                  <select id="practice-type" class="mt-1 block w-full rounded-lg border-green-200 shadow-sm focus:border-green-500 focus:ring-green-500 py-3 px-4 border">
                    <option>Select your specialty</option>
                    <option>Primary Care</option>
                    <option>Internal Medicine</option>
                    <option>Family Medicine</option>
                    <option>Pediatrics</option>
                    <option>Cardiology</option>
                    <option>Other Specialty</option>
                  </select>
                </div>

                <div>
                  <label for="message" class="block text-sm font-medium text-slate-700">How can we help?</label>
                  <textarea id="message" rows="4" class="mt-1 block w-full rounded-lg border-green-200 shadow-sm focus:border-green-500 focus:ring-green-500 py-3 px-4 border"></textarea>
                </div>

                <div class="flex items-center">
                  <input id="privacy-policy" type="checkbox" class="h-4 w-4 rounded border-green-300 text-green-600 focus:ring-green-500" />
                  <label for="privacy-policy" class="ml-2 block text-sm text-slate-700">
                    I agree to the <a href="#" class="text-green-600 hover:text-green-500">Privacy Policy</a>
                  </label>
                </div>

                <div>
                  <button type="submit" class="w-full flex justify-center items-center py-3 px-6 border border-transparent rounded-lg shadow-md text-lg font-medium text-white bg-green-600 hover:bg-green-700 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-green-500">
                    Send Message
                    <PaperAirplaneIcon class="ml-2 h-5 w-5" />
                  </button>
                </div>
              </form>
            </div>
          </div>

          <!-- Contact Info & Demo -->
          <div class="space-y-8">
            <div class="bg-white p-8 rounded-2xl shadow-xl border border-green-100 transform hover:scale-105 transition-transform duration-300">
              <h2 class="text-2xl font-bold text-teal-900 mb-6 flex items-center">
                <InformationCircleIcon class="h-8 w-8 text-green-500 mr-3" />
                Contact information
              </h2>
              <div class="space-y-6">
                <div class="flex items-start p-4 rounded-xl hover:bg-green-100 transition-colors">
                  <div class="flex-shrink-0 bg-green-100 p-3 rounded-full">
                    <PhoneIcon class="h-6 w-6 text-green-600" />
                  </div>
                  <div class="ml-4">
                    <h3 class="text-lg font-medium text-teal-900">Phone</h3>
                    <p class="text-slate-600">(555) DOC-2DOC</p>
                  </div>
                </div>
                <div class="flex items-start p-4 rounded-xl hover:bg-green-100 transition-colors">
                  <div class="flex-shrink-0 bg-green-100 p-3 rounded-full">
                    <EnvelopeIcon class="h-6 w-6 text-green-600" />
                  </div>
                  <div class="ml-4">
                    <h3 class="text-lg font-medium text-teal-900">Email</h3>
                    <p class="text-slate-600">hello@doc2doc.health</p>
                  </div>
                </div>
                <div class="flex items-start p-4 rounded-xl hover:bg-green-100 transition-colors">
                  <div class="flex-shrink-0 bg-green-100 p-3 rounded-full">
                    <MapPinIcon class="h-6 w-6 text-green-600" />
                  </div>
                  <div class="ml-4">
                    <h3 class="text-lg font-medium text-teal-900">Headquarters</h3>
                    <p class="text-slate-600">123 Medical Innovation Drive<br>Boston, MA 02115</p>
                  </div>
                </div>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- FAQ Section -->
    <section class="py-20 bg-green-50 animate-section slide-right">
      <div class="max-w-7xl mx-auto px-6 lg:px-8">
        <div class="text-center mb-16">
          <span class="inline-block px-4 py-2 text-sm font-semibold text-green-600 bg-green-100 rounded-full mb-4">
            HAVE QUESTIONS?
          </span>
          <h2 class="text-3xl font-bold text-teal-900 sm:text-4xl">
            Frequently Asked Questions
          </h2>
        </div>

        <div class="max-w-3xl mx-auto">
          <div class="space-y-4">
            <div v-for="(faq, index) in faqs" :key="index" class="bg-white border border-green-100 rounded-xl overflow-hidden hover:shadow-md transition-shadow">
              <button @click="toggleFaq(index)" class="w-full px-6 py-4 text-left focus:outline-none flex justify-between items-center">
                <span class="font-medium text-teal-900">{{ faq.question }}</span>
                <ChevronDownIcon class="h-5 w-5 text-green-600 transition-transform" :class="{ 'transform rotate-180': faq.open }" />
              </button>
              <div v-show="faq.open" class="px-6 pb-4 text-slate-600">
                {{ faq.answer }}
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

  </div>
</template>

<script setup>
import { ref } from 'vue'
import { 
  PhoneIcon,
  EnvelopeIcon,
  MapPinIcon,
  ChevronDownIcon,
  ChatBubbleLeftRightIcon,
  InformationCircleIcon,
  PaperAirplaneIcon
} from '@heroicons/vue/24/outline'
import { onMounted } from 'vue'

const faqs = ref([
  {
    question: "How quickly can I get started with doc2doc.health?",
    answer: "Most physicians can onboard within 24-48 hours. We'll connect with your EMR and match you with a physician scribe who understands your specialty.",
    open: false
  },
  {
    question: "Is doc2doc.health HIPAA compliant?",
    answer: "Absolutely. We use enterprise-grade security including end-to-end encryption, strict access controls, and regular audits to ensure complete HIPAA compliance.",
    open: false
  },
  {
    question: "What EMR systems do you support?",
    answer: "We're compatible with all major EMRs including Epic, Cerner, Meditech, Athenahealth, eClinicalWorks, and more. Our team will configure the optimal workflow for your system.",
    open: false
  },
  {
    question: "How does pricing work?",
    answer: "We offer flexible plans based on your volume and needs. Most physicians save 50%+ compared to traditional scribes while getting higher quality documentation from fellow MDs.",
    open: false
  },
  {
    question: "Can I try before committing?",
    answer: "Yes! We offer a 14-day free trial so you can experience the doc2doc.health difference with no obligation.",
    open: false
  }
])

const toggleFaq = (index) => {
  faqs.value[index].open = !faqs.value[index].open
}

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
@keyframes textGlow {
  0%, 100% { text-shadow: 0 0 5px rgba(13,148,136,0.5), 0 0 10px rgba(34,197,94,0.5); }
  50% { text-shadow: 0 0 10px rgba(13,148,136,0.8), 0 0 20px rgba(34,197,94,0.7); }
}
.animate-text-glow { animation: textGlow 2.5s infinite ease-in-out; }

@keyframes pulse-slow {
  0%, 100% { transform: scale(1); opacity: 0.6; }
  50% { transform: scale(1.05); opacity: 0.8; }
}
.animate-pulse-slow { animation: pulse-slow 5s infinite ease-in-out; }
.delay-1000 { animation-delay: 1s; }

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