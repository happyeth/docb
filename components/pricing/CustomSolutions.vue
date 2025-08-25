<template>
  <section class="py-20 bg-white">
    <div class="max-w-7xl mx-auto px-6 lg:px-8">
      <div class="bg-gradient-to-r from-blue-900 to-blue-700 rounded-2xl p-8 md:p-12 text-white shadow-xl">
        <div class="md:flex items-center justify-between">
          <div class="md:w-2/3 mb-8 md:mb-0">
            <h2 class="text-2xl font-bold mb-4">Need a Custom Solution?</h2>
            <p class="text-blue-100">
              Our goal is to provide a service that is both effective and affordable. 
              Contact us directly to discuss how Doc2Doc can transform your practice with a tailored plan.
            </p>
          </div>
          <div class="md:w-1/3 text-center md:text-right">
            <button 
              @click="navigateTo('/contact')" 
              class="px-8 py-3 bg-yellow-400 text-blue-900 font-semibold rounded-lg hover:bg-yellow-500 transition-colors shadow-lg"
            >
              Get Custom Quote
            </button>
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