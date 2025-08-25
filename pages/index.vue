<template>
  <div class="bg-white">
    <HomeWelcomeSection />
    <HomePitchSection />
    <HomeProblemSection />
    <HomeSolutionSection />
    <HomeCtaSection />
  </div>
</template>

<script setup>
// Import components
import HomeWelcomeSection from '@/components/home/WelcomeSection.vue'
import HomePitchSection from '@/components/home/PitchSection.vue'
import HomeProblemSection from '@/components/home/ProblemSection.vue'
import HomeSolutionSection from '@/components/home/SolutionSection.vue'
import HomeCtaSection from '@/components/home/CtaSection.vue'

// Register Chart.js globally (if not already done in a plugin)
import { Chart as ChartJS, Title, Tooltip, Legend, BarElement, ArcElement, CategoryScale, LinearScale } from 'chart.js'
ChartJS.register(Title, Tooltip, Legend, BarElement, ArcElement, CategoryScale, LinearScale)
</script>