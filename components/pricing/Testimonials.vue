<template>
  <section class="py-20 bg-blue-50">
    <div class="max-w-7xl mx-auto px-6 lg:px-8">
      <div class="text-center mb-16">
        <h2 class="text-3xl font-bold text-blue-900 sm:text-4xl mb-6">
          What Our Founding Partners Say
        </h2>
        <div class="h-1 w-20 bg-yellow-500 mx-auto"></div>
      </div>

      <div class="grid md:grid-cols-2 gap-8">
        <TestimonialCard 
          :testimonial="testimonials[0]"
        />
        <TestimonialCard 
          :testimonial="testimonials[1]"
        />
      </div>
    </div>
  </section>
</template>

<script setup>
import TestimonialCard from '@/components/pricing/TestimonialCard.vue'

const testimonials = [
  {
    text: '"The founding partner discount made it risk-free to try Doc2Doc. Now I can\'t imagine practicing without it. The time savings alone are worth triple what I pay."',
    author: 'Dr. Sarah Johnson',
    specialty: 'Internal Medicine',
    initials: 'SJ'
  },
  {
    text: '"As an early adopter, I not only got half-off pricing but also personalized onboarding. The ROI has been incredible - I see more patients with less stress."',
    author: 'Dr. Michael Chen',
    specialty: 'Cardiology',
    initials: 'MC'
  }
]
</script>