<template>
  <div class="bg-white">
    <PricingHeroSection />
    <PricingValueProposition />
    <PricingCards />
    <PricingCustomSolutions />
    <PricingFinalCTA />
  </div>
</template>

<script setup>
// Import all pricing components
import PricingHeroSection from '@/components/pricing/HeroSection.vue'
import PricingValueProposition from '@/components/pricing/ValueProposition.vue'
import PricingCards from '@/components/pricing/PricingCards.vue'
import PricingCustomSolutions from '@/components/pricing/CustomSolutions.vue'
import PricingTestimonials from '@/components/pricing/Testimonials.vue'
import PricingFinalCTA from '@/components/pricing/FinalCTA.vue'

// Set page metadata
useHead({
  title: 'Pricing - Doc2Doc',
  meta: [
    {
      name: 'description',
      content: 'Exclusive pricing for our founding partners. Get 50% off our medical scribe services.'
    }
  ]
})
</script>