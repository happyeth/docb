<template>
  <section class="py-2 bg-white-400 text-blue-900">
    <div class="text-center mt-16 bg-blue-900  p-12 text-white shadow-xl">
        <h3 class="text-2xl md:text-3xl font-bold mb-6">Ready to Reclaim Your Time?</h3>
        <p class="text-xl text-blue-100 mb-8 max-w-3xl mx-auto">
          Join hundreds of physicians who are already saving hours each week with Doc2Doc Health
        </p>
        <button @click="$router.push('/contact')" class="bg-yellow-500 hover:bg-yellow-400 text-blue-900 font-bold py-4 px-10 rounded-full text-lg transition-all duration-300 transform hover:scale-105 shadow-lg">
          Book a Demo Today
        </button>
      </div>
  </section>
</template>

<script>
export default {
  name: 'ServicesCtaSection',
  methods: {
    navigateTo(path) {
      this.$router.push(path);
    }
  }
}
</script>