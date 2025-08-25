<template>
  <section class="py-20 bg-blue-900 text-white">
    <div class="max-w-7xl mx-auto px-6 lg:px-8">
      <div class="text-center mb-16">
        <h2 class="text-3xl font-bold sm:text-4xl mb-6">
          Trusted by Physicians
        </h2>
        <div class="h-1 w-20 bg-yellow-500 mx-auto"></div>
      </div>

      <div class="grid md:grid-cols-2 gap-8">
        <div v-for="(testimonial, index) in testimonials" :key="index" class="bg-blue-800 p-8 rounded-xl">
          <div class="flex mb-4">
            <StarIcon v-for="i in 5" :key="i" class="h-5 w-5 text-yellow-400" />
          </div>
          <p class="italic text-blue-100 mb-6">"{{ testimonial.quote }}"</p>
          <div class="flex items-center">
            <img :src="testimonial.avatar" :alt="testimonial.name" class="h-12 w-12 rounded-full" />
            <div class="ml-4">
              <h3 class="font-semibold">{{ testimonial.name }}</h3>
              <p class="text-blue-300 text-sm">{{ testimonial.title }}</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import { StarIcon } from '@heroicons/vue/24/outline'

export default {
  name: 'TestimonialsSection',
  components: {
    StarIcon
  },
  data() {
    return {
      testimonials: [
        {
          name: 'Dr. Sarah Johnson',
          title: 'Internal Medicine',
          quote: 'Doc2Doc has given me back my evenings with family. The physician-level understanding of my notes is unparalleled.',
          avatar: 'https://images.unsplash.com/photo-1594824476967-48c8b964273f?ixlib=rb-1.2.1&auto=format&fit=crop&w=200&h=200&q=80'
        },
        {
          name: 'Dr. Michael Chen',
          title: 'Cardiology',
          quote: 'My inbox management is now handled by professionals who understand cardiology. The quality of responses has improved dramatically.',
          avatar: 'https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?ixlib=rb-1.2.1&auto=format&fit=crop&w=200&h=200&q=80'
        }
      ]
    }
  }
}
</script>