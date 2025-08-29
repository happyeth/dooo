<template>
  <section class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-12">
    <!-- Header -->
    <div class="mb-8">
      <h1 class="text-3xl font-bold text-slate-900">MDscribe Burnout & Savings Calculator</h1>
      <p class="text-slate-600">
        Estimate your burnout risk and potential time & financial savings by using MDscribe support.
      </p>
    </div>

    <!-- Burnout Score Calculator -->
    <div class="bg-white rounded-2xl shadow p-6 mb-8">
      <h2 class="text-xl font-semibold text-slate-800 mb-4">Burnout Score Calculator</h2>

      <div class="grid md:grid-cols-2 gap-4">
        <div>
          <label class="block text-sm font-semibold text-slate-700">Hours on EHRs</label>
          <input v-model.number="ehrHours" type="number" step="0.5" class="input" />
        </div>

        <div>
          <label class="block text-sm font-semibold text-slate-700">Admin Task %</label>
          <input v-model.number="adminPct" type="number" step="1" min="0" max="100" class="input" />
        </div>

        <div>
          <label class="block text-sm font-semibold text-slate-700">Patients Seen / Day</label>
          <input v-model.number="patientsBurnout" type="number" class="input" />
        </div>

        <div>
          <label class="block text-sm font-semibold text-slate-700">Control (1-5)</label>
          <input v-model.number="control" type="range" min="1" max="5" step="1" class="w-full" />
        </div>

        <div>
          <label class="block text-sm font-semibold text-slate-700">Work-Life Balance (1-5)</label>
          <input v-model.number="wlb" type="range" min="1" max="5" step="1" class="w-full" />
        </div>

        <div>
          <label class="block text-sm font-semibold text-slate-700">Drained (1-5)</label>
          <input v-model.number="drained" type="range" min="1" max="5" step="1" class="w-full" />
        </div>
      </div>

      <div class="grid md:grid-cols-2 gap-4 mt-4">
        <div class="stat">Burnout Score <span>{{ burnoutScore.toFixed(1) }}</span></div>
        <div class="stat">Risk Level <span>{{ riskLevel }}</span></div>
      </div>
    </div>

    <!-- Time & Financial Savings Estimator -->
    <div class="bg-white rounded-2xl shadow p-6 mb-8">
      <h2 class="text-xl font-semibold text-slate-800 mb-4">Time & Financial Savings Estimator</h2>

      <div class="grid md:grid-cols-2 gap-4">
        <div>
          <label class="block text-sm font-semibold text-slate-700">Patients Seen / Day</label>
          <input v-model.number="patients" type="number" class="input" />
        </div>
        <div>
          <label class="block text-sm font-semibold text-slate-700">Minutes Charting / Patient</label>
          <input v-model.number="minsPerPt" type="number" class="input" />
        </div>
        <div>
          <label class="block text-sm font-semibold text-slate-700">Inbox/Admin Hours per Day</label>
          <input v-model.number="inboxHours" type="number" class="input" />
        </div>
        <div>
          <label class="block text-sm font-semibold text-slate-700">Hourly Rate ($)</label>
          <input v-model.number="hourlyRate" type="number" class="input" />
        </div>
        <div>
          <label class="block text-sm font-semibold text-slate-700">Workdays / Month</label>
          <input v-model.number="workdays" type="number" class="input" />
        </div>
        <div>
          <label class="block text-sm font-semibold text-slate-700">Assumed Time Savings (%)</label>
          <input v-model.number="savingsPct" type="range" min="10" max="80" step="5" class="w-full" />
        </div>
        <div>
          <label class="block text-sm font-semibold text-slate-700">Service Monthly Fee ($)</label>
          <input v-model.number="serviceFee" type="number" class="input" />
        </div>
      </div>

      <div class="grid md:grid-cols-3 gap-4 mt-4">
        <div class="stat">Minutes / Month <span>{{ minutesPerMonth }}</span></div>
        <div class="stat">Hours / Month <span>{{ hoursPerMonth.toFixed(1) }}</span></div>
        <div class="stat">Hours Saved / Month <span>{{ hoursSaved.toFixed(1) }}</span></div>
        <div class="stat">Annual Gross Savings <span>${{ annualSavings.toLocaleString() }}</span></div>
        <div class="stat">Net Annual Savings <span>${{ netSavings.toLocaleString() }}</span></div>
      </div>
    </div>

    <!-- CTA -->
    <div class="bg-gradient-to-r from-teal-50 to-green-50 rounded-2xl shadow p-6 mb-8">
      <h2 class="text-xl font-semibold text-slate-900">Next Step: Reclaim Your Time</h2>
      <p class="text-slate-700 mt-2">
        See your personalized estimate above. If you're in the Yellow, Orange, or Red zone, a short
        pilot can translate those saved hours into fewer late nights and a calmer inbox.
      </p>
      <a href="/contact" class="inline-block mt-4 px-6 py-3 rounded-full bg-gradient-to-r from-teal-600 to-green-500 text-white font-semibold shadow hover:scale-105 transition">
        Book a Free Demo
      </a>
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'

/* Burnout form state */
const ehrHours = ref(3)
const adminPct = ref(25)
const patientsBurnout = ref(18)
const control = ref(3)
const wlb = ref(3)
const drained = ref(3)

/* Savings form state */
const patients = ref(18)
const minsPerPt = ref(12)
const inboxHours = ref(1)
const hourlyRate = ref(200)
const workdays = ref(20)
const savingsPct = ref(50)
const serviceFee = ref(2000)

/* Computed burnout score */
const burnoutScore = computed(() => {
  return (ehrHours.value * 4) +
         (adminPct.value * 0.15) +
         ((6 - control.value) * 4) +
         ((6 - wlb.value) * 4) +
         (drained.value * 6) +
         (patientsBurnout.value * 0.5)
})

const riskLevel = computed(() => {
  if (burnoutScore.value > 85) return 'Red (Critical)'
  if (burnoutScore.value > 65) return 'Orange (Unsustainable)'
  if (burnoutScore.value > 40) return 'Yellow (Strain)'
  return 'Green (Low)'
})

/* Computed savings */
const minutesPerMonth = computed(() => patients.value * minsPerPt.value * workdays.value)
const hoursPerMonth = computed(() => (minutesPerMonth.value / 60) + (inboxHours.value * workdays.value))
const hoursSaved = computed(() => hoursPerMonth.value * (savingsPct.value / 100))
const annualSavings = computed(() => hoursSaved.value * hourlyRate.value * 12)
const netSavings = computed(() => annualSavings.value - (serviceFee.value * 12))
</script>

<style scoped>
.input {
  @apply w-full p-2 border border-gray-300 rounded-lg;
}
.stat {
  @apply bg-slate-100 rounded-lg p-4 text-center;
}
.stat span {
  @apply block text-lg font-bold mt-1;
}
</style>
