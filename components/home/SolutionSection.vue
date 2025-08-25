<template>
  <section class="py-16 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="text-center mb-12">
        <h2 class="text-3xl font-extrabold text-blue-900 sm:text-4xl">
          Put Your Burden On Us
        </h2>
        <div class="mt-4 h-1 w-20 bg-yellow-500 mx-auto"></div>
        <p class="mt-6 max-w-3xl mx-auto text-lg text-gray-600">
          Save a minimum of 10 hours a week with our specialized MD scribe service. doc2doc.health is designed to give you back the time you deserve, both in your clinical practice and in your personal life.
        </p>
      </div>

      <div class="grid md:grid-cols-2 gap-12">
        <div>
          <div class="bg-blue-50 rounded-2xl p-8 h-full">
            <h3 class="text-xl font-bold text-blue-900 mb-4">Our Physician Scribe Difference</h3>
            <p class="text-gray-700 mb-6">
              Our scribes are not just assistants—they are critically trained physicians who understand what is medically relevant. They seamlessly handle your administrative workload so you can focus on what matters most.
            </p>
            <div class="space-y-4">
              <div class="flex items-start">
                <div class="flex-shrink-0 mt-1">
                  <div class="h-5 w-5 rounded-full bg-yellow-400 flex items-center justify-center">
                    <CheckIcon class="h-3 w-3 text-blue-900" />
                  </div>
                </div>
                <p class="ml-3 text-gray-700">More Time for Your Family: Say goodbye to after-hours charting and the stress that follows you home.</p>
              </div>
              <div class="flex items-start">
                <div class="flex-shrink-0 mt-1">
                  <div class="h-5 w-5 rounded-full bg-yellow-400 flex items-center justify-center">
                    <CheckIcon class="h-3 w-3 text-blue-900" />
                  </div>
                </div>
                <p class="ml-3 text-gray-700">More Time for Clinical Practice: Be more present and focused during patient encounters.</p>
              </div>
              <div class="flex items-start">
                <div class="flex-shrink-0 mt-1">
                  <div class="h-5 w-5 rounded-full bg-yellow-400 flex items-center justify-center">
                    <CheckIcon class="h-3 w-3 text-blue-900" />
                  </div>
                </div>
                <p class="ml-3 text-gray-700">A Happier, More Stress-Free Life: Offload the tasks that lead to burnout and reclaim your joy in medicine.</p>
              </div>
            </div>
          </div>
        </div>
        <div>
          <div class="bg-blue-900 rounded-2xl p-8 h-full text-white">
            <h3 class="text-xl font-bold text-yellow-400 mb-4">How It Works</h3>
            <div class="space-y-6">
              <div class="flex">
                <div class="flex-shrink-0">
                  <div class="h-10 w-10 rounded-full bg-yellow-400 flex items-center justify-center text-blue-900 font-bold">1</div>
                </div>
                <div class="ml-4">
                  <h4 class="text-lg font-semibold">Sign Up</h4>
                  <p class="mt-1 text-blue-200">Register for your free trial and connect your EHR system.</p>
                </div>
              </div>
              <div class="flex">
                <div class="flex-shrink-0">
                  <div class="h-10 w-10 rounded-full bg-yellow-400 flex items-center justify-center text-blue-900 font-bold">2</div>
                </div>
                <div class="ml-4">
                  <h4 class="text-lg font-semibold">Get Matched</h4>
                  <p class="mt-1 text-blue-200">We pair you with a physician scribe trained in your specialty.</p>
                </div>
              </div>
              <div class="flex">
                <div class="flex-shrink-0">
                  <div class="h-10 w-10 rounded-full bg-yellow-400 flex items-center justify-center text-blue-900 font-bold">3</div>
                </div>
                <div class="ml-4">
                  <h4 class="text-lg font-semibold">Reclaim Your Time</h4>
                  <p class="mt-1 text-blue-200">Watch your administrative burden disappear while maintaining clinical accuracy.</p>
                </div>
              </div>
            </div>
            <div class="mt-8">
              <button 
                @click="navigateTo('/contact')" 
                class="w-full px-6 py-3 text-base font-medium rounded-md text-blue-900 bg-yellow-400 hover:bg-yellow-500 shadow-lg hover:shadow-xl transition-all"
              >
                Schedule a Demo
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { CheckIcon } from '@heroicons/vue/24/outline'

const router = useRouter()

const navigateTo = (path) => {
  router.push(path)
}
</script>