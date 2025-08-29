<template>
  <section class="relative bg-gradient-to-br from-teal-50 via-white to-green-50 overflow-hidden py-20">
    <!-- Decorative background shapes -->
    <div class="absolute top-0 left-0 w-64 h-64 bg-teal-200/30 rounded-full blur-3xl -translate-x-1/2 -translate-y-1/2"></div>
    <div class="absolute bottom-0 right-0 w-80 h-80 bg-green-300/30 rounded-full blur-3xl translate-x-1/3 translate-y-1/3"></div>

    <div class="relative z-10 max-w-7xl mx-auto px-6 lg:px-8">
      <div class="text-center mb-16">
        <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">
          Our Core Services
        </h2>
        <div class="h-1 w-20 bg-gradient-to-r from-teal-600 to-green-500 mx-auto rounded-full"></div>
      </div>

      <div class="grid md:grid-cols-2 gap-12">
        <!-- Medical Charting -->
        <div
          class="bg-white p-8 rounded-2xl shadow-lg border-t-4 border-gradient-to-r from-teal-600 to-green-500 transform transition-all duration-300 hover:scale-105 hover:shadow-2xl"
        >
          <div class="flex items-center mb-6">
            <div class="h-12 w-12 bg-teal-100 rounded-lg flex items-center justify-center mr-4">
              <DocumentTextIcon class="h-6 w-6 text-teal-600" />
            </div>
            <h3 class="text-2xl font-bold text-slate-900">Medical Charting</h3>
          </div>
          <p class="text-gray-700 mb-6">
            Our scribes manage your clinical documentation, ensuring every chart is accurate, complete, and up-to-date.
          </p>
          <ul class="space-y-3">
            <li class="flex items-start">
              <div class="flex-shrink-0 mt-1">
                <div class="h-5 w-5 rounded-full bg-teal-400 flex items-center justify-center">
                  <CheckIcon class="h-3 w-3 text-white" />
                </div>
              </div>
              <p class="ml-3 text-gray-700">Real-time documentation during patient encounters</p>
            </li>
            <li class="flex items-start">
              <div class="flex-shrink-0 mt-1">
                <div class="h-5 w-5 rounded-full bg-teal-400 flex items-center justify-center">
                  <CheckIcon class="h-3 w-3 text-white" />
                </div>
              </div>
              <p class="ml-3 text-gray-700">Completing all follow-up notes and coding</p>
            </li>
            <li class="flex items-start">
              <div class="flex-shrink-0 mt-1">
                <div class="h-5 w-5 rounded-full bg-teal-400 flex items-center justify-center">
                  <CheckIcon class="h-3 w-3 text-white" />
                </div>
              </div>
              <p class="ml-3 text-gray-700">Finalizing patient records and visit summaries</p>
            </li>
          </ul>
        </div>

        <!-- Inbox Management -->
        <div
          class="bg-white p-8 rounded-2xl shadow-lg border-t-4 border-gradient-to-r from-teal-600 to-green-500 transform transition-all duration-300 hover:scale-105 hover:shadow-2xl"
        >
          <div class="flex items-center mb-6">
            <div class="h-12 w-12 bg-green-100 rounded-lg flex items-center justify-center mr-4">
              <InboxIcon class="h-6 w-6 text-green-600" />
            </div>
            <h3 class="text-2xl font-bold text-slate-900">Inbox Management</h3>
          </div>
          <p class="text-gray-700 mb-6">
            We act as a professional extension of your practice, managing the constant flow of messages and lab results in your EMR inbox.
          </p>
          <ul class="space-y-3">
            <li class="flex items-start">
              <div class="flex-shrink-0 mt-1">
                <div class="h-5 w-5 rounded-full bg-green-400 flex items-center justify-center">
                  <CheckIcon class="h-3 w-3 text-white" />
                </div>
              </div>
              <p class="ml-3 text-gray-700">Triaging and prioritizing messages from patients and staff</p>
            </li>
            <li class="flex items-start">
              <div class="flex-shrink-0 mt-1">
                <div class="h-5 w-5 rounded-full bg-green-400 flex items-center justify-center">
                  <CheckIcon class="h-3 w-3 text-white" />
                </div>
              </div>
              <p class="ml-3 text-gray-700">Following up on lab results and documenting them in the patient's chart</p>
            </li>
            <li class="flex items-start">
              <div class="flex-shrink-0 mt-1">
                <div class="h-5 w-5 rounded-full bg-green-400 flex items-center justify-center">
                  <CheckIcon class="h-3 w-3 text-white" />
                </div>
              </div>
              <p class="ml-3 text-gray-700">Responding to routine patient inquiries and prescription refill requests</p>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import { DocumentTextIcon, InboxIcon, CheckIcon } from '@heroicons/vue/24/outline'

export default {
  name: 'ServicesSection',
  components: {
    DocumentTextIcon,
    InboxIcon,
    CheckIcon
  }
}
</script>
