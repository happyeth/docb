<template>
  <div class="bg-white">
    <ServicesHeroSection />
    <ServicesValueProposition />
    <ServicesSection />
    <BenefitsSection />
    <HowItWorksSection />
    <TestimonialsSection />
    <ServicesCtaSection />
  </div>
</template>

<script>
import ServicesHeroSection from '@/components/services/HeroSection.vue'
import ServicesValueProposition from '@/components/services/ValueProposition.vue'
import ServicesSection from '@/components/services/ServicesSection.vue'
import BenefitsSection from '@/components/services/BenefitsSection.vue'
import HowItWorksSection from '@/components/services/HowItWorksSection.vue'
import TestimonialsSection from '@/components/services/TestimonialsSection.vue'
import ServicesCtaSection from '@/components/services/ServicesCtaSection.vue'

export default {
  name: 'ServicesPage',
  components: {
    ServicesHeroSection,
    ServicesValueProposition,
    ServicesSection,
    BenefitsSection,
    HowItWorksSection,
    TestimonialsSection,
    ServicesCtaSection
  }
}
</script>

<style>
.bg-blue-900 {
  background-color: #1e3a8a;
}
.bg-blue-800 {
  background-color: #1e40af;
}
.bg-blue-50 {
  background-color: #eff6ff;
}
.text-blue-900 {
  color: #1e3a8a;
}
.text-blue-100 {
  color: #dbeafe;
}
.text-blue-300 {
  color: #93c5fd;
}
.bg-yellow-400 {
  background-color: #facc15;
}
.bg-yellow-100 {
  background-color: #fef9c3;
}
.text-yellow-400 {
  color: #facc15;
}
.text-yellow-600 {
  color: #ca8a04;
}
</style>