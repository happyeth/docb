<template>
  <section class="py-16 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="lg:flex lg:items-center lg:justify-between">
        <div class="lg:w-1/2">
          <h2 class="text-3xl font-extrabold text-blue-900 sm:text-4xl">
            Are you spending your evenings catching up on charting instead of with your family?
          </h2>
          <p class="mt-6 text-lg text-gray-600">
            My team of physician scribes can help. We provide a physician's eye to your administrative tasks, ensuring clinical accuracy and saving you hours of work each week. Unlike a typical MA or AI, our scribes are critically trained to understand what is relevant and not.
          </p>
          <div class="mt-8">
            <button 
              @click="navigateTo('/contact')" 
              class="px-8 py-3 text-base font-medium rounded-md text-blue-900 bg-yellow-400 hover:bg-yellow-500 shadow-lg hover:shadow-xl transition-all"
            >
              Start Free Trial
            </button>
          </div>
        </div>
        <div class="mt-10 lg:mt-0 lg:w-1/2 lg:pl-12">
          <div class="bg-blue-50 rounded-2xl p-8 shadow-inner border-2 border-blue-100">
            <div class="relative aspect-w-16 aspect-h-9">
              <div class="absolute inset-0 bg-blue-200 rounded-lg flex items-center justify-center">
                <span class="text-blue-800 text-lg font-medium">Physician working late animation</span>
              </div>
            </div>
            <div class="mt-6 text-center">
              <p class="text-blue-900 font-medium">"Doc2Doc gave me back 12 hours a week with my family"</p>
              <p class="text-sm text-gray-600 mt-2">- Dr. Sarah Johnson, Internal Medicine</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const router = useRouter()

const navigateTo = (path) => {
  router.push(path)
}
</script>