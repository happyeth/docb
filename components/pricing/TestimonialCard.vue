<template>
  <div class="bg-white p-8 rounded-xl shadow-md">
    <div class="flex mb-4">
      <StarIcon 
        v-for="n in 5" 
        :key="n" 
        class="h-5 w-5 text-yellow-400" 
      />
    </div>
    <p class="italic text-gray-700 mb-6">
      {{ testimonial.text }}
    </p>
    <div class="flex items-center">
      <div class="h-12 w-12 rounded-full bg-blue-100 flex items-center justify-center text-blue-900 font-bold mr-4">
        {{ testimonial.initials }}
      </div>
      <div>
        <h3 class="font-semibold">{{ testimonial.author }}</h3>
        <p class="text-gray-500 text-sm">{{ testimonial.specialty }}</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { StarIcon } from '@heroicons/vue/24/outline'

const props = defineProps({
  testimonial: {
    type: Object,
    required: true
  }
})
</script>