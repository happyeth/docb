<template>
  <div 
    class="bg-white rounded-xl shadow-lg overflow-hidden border-2"
    :class="{
      'border-yellow-400 transform scale-105 z-10 shadow-2xl': isPopular,
      'border-blue-200': !isPopular
    }"
  >
    <div 
      v-if="isPopular" 
      class="bg-yellow-400 text-blue-900 px-4 py-2 text-center font-bold"
    >
      MOST POPULAR
    </div>
    
    <div class="px-6 py-8">
      <h3 class="text-2xl font-bold text-blue-900 mb-2">{{ plan.name }}</h3>
      <p class="text-gray-600 mb-6">{{ plan.description }}</p>
      <div class="mb-6">
        <span class="text-4xl font-bold text-blue-900">{{ plan.discountedPrice }}</span>
        <span class="text-gray-500 line-through ml-2">{{ plan.originalPrice }}</span>
        <span class="block text-yellow-600 font-medium">50% OFF</span>
      </div>
      <ul class="space-y-3 mb-8">
        <li 
          v-for="(feature, index) in plan.features" 
          :key="index" 
          class="flex items-start"
        >
          <CheckIcon class="h-5 w-5 text-green-500 mt-0.5 mr-2" />
          <span>{{ feature }}</span>
        </li>
      </ul>
    </div>
    <div class="px-6 pb-8">
      <button 
        @click="navigateTo('/contact')" 
        class="w-full px-6 py-3 font-semibold rounded-lg transition-colors"
        :class="{
          'bg-blue-900 text-white hover:bg-blue-800 shadow-lg': isPopular,
          'border-2 border-blue-900 text-blue-900 hover:bg-blue-50': !isPopular
        }"
      >
        {{ plan.buttonText }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { CheckIcon } from '@heroicons/vue/24/outline'

const router = useRouter()
const props = defineProps({
  plan: {
    type: Object,
    required: true
  },
  isPopular: {
    type: Boolean,
    default: false
  }
})

const navigateTo = (path) => {
  router.push(path)
}
</script>