<template>
  <section class="py-20 bg-white">
    <div class="max-w-7xl mx-auto px-6 lg:px-8">
      <div class="text-center mb-16">
        <h2 class="text-3xl font-bold text-blue-900 sm:text-4xl mb-4">
          Burnout & Savings Calculator
        </h2>
        <p class="text-lg text-gray-600 max-w-4xl mx-auto">
          Estimate your potential time saved and burnout reduction when using doc2doc.health’s AI-assisted charting service.
        </p>
      </div>

      <!-- Calculator Card -->
      <div class="max-w-3xl mx-auto bg-gray-50 rounded-2xl shadow-lg p-8">
        <form @submit.prevent="calculateSavings" class="space-y-6">
          <!-- Hours per week -->
          <div>
            <label class="block text-gray-700 font-semibold mb-2">Hours spent on charting per week</label>
            <input
              v-model.number="hoursPerWeek"
              type="number"
              min="0"
              class="w-full border border-gray-300 rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-500 focus:outline-none"
            />
          </div>

          <!-- Hourly rate -->
          <div>
            <label class="block text-gray-700 font-semibold mb-2">Your hourly rate ($)</label>
            <input
              v-model.number="hourlyRate"
              type="number"
              min="0"
              class="w-full border border-gray-300 rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-500 focus:outline-none"
            />
          </div>

          <!-- Burnout reduction -->
          <div>
            <label class="block text-gray-700 font-semibold mb-2">Estimated burnout reduction (%)</label>
            <input
              v-model.number="burnoutReduction"
              type="number"
              min="0"
              max="100"
              class="w-full border border-gray-300 rounded-lg px-4 py-2 focus:ring-2 focus:ring-blue-500 focus:outline-none"
            />
          </div>

          <button
            type="submit"
            class="w-full bg-blue-900 text-white font-semibold py-3 rounded-lg hover:bg-blue-800 transition"
          >
            Calculate
          </button>
        </form>

        <!-- Results -->
        <div v-if="results" class="mt-8 bg-white rounded-lg shadow p-6 text-center">
          <h3 class="text-xl font-bold text-blue-900">Results</h3>
          <p class="mt-4 text-gray-700">
            You could save <span class="font-semibold text-blue-900">{{ results.hoursSaved }}</span> hours per week.
          </p>
          <p class="mt-2 text-gray-700">
            That’s worth approximately <span class="font-semibold text-blue-900">${{ results.moneySaved }}</span> per month.
          </p>
          <p class="mt-2 text-gray-700">
            Estimated burnout reduction: <span class="font-semibold text-blue-900">{{ burnoutReduction }}%</span>
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: "BurnoutCalculator",
  data() {
    return {
      hoursPerWeek: null,
      hourlyRate: null,
      burnoutReduction: null,
      results: null,
    };
  },
  methods: {
    calculateSavings() {
      if (this.hoursPerWeek && this.hourlyRate) {
        const hoursSaved = (this.hoursPerWeek * 0.5).toFixed(1); // Assume 50% reduction
        const moneySaved = (hoursSaved * this.hourlyRate * 4).toFixed(2); // Monthly
        this.results = { hoursSaved, moneySaved };
      }
    },
  },
};
</script>
