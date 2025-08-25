<template>
  <section class="relative bg-blue-900 text-white overflow-hidden">
    <div class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1576091160550-2173dba999ef?ixlib=rb-1.2.1&auto=format&fit=crop&w=1500&q=80')] bg-cover bg-center opacity-20"></div>
    <div class="relative max-w-7xl mx-auto px-6 py-24 sm:py-32 lg:px-8 text-center">
      <h1 class="text-4xl font-bold tracking-tight sm:text-5xl lg:text-6xl mb-6">
        <span class="block">Physician-Powered</span>
        <span class="block text-yellow-400">Medical Scribing</span>
      </h1>
      <p class="text-xl text-blue-100 max-w-3xl mx-auto">
        Unparalleled clinical documentation by physicians, for physicians
      </p>
      <div class="mt-10 flex justify-center gap-4">
        <button 
          @click="navigateTo('/contact')" 
          class="px-8 py-3 rounded-lg bg-yellow-400 text-blue-900 font-semibold hover:bg-yellow-500 transition-colors shadow-lg"
        >
          Contact Us
        </button>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'ServicesHeroSection',
  methods: {
    navigateTo(path) {
      this.$router.push(path);
    }
  }
}
</script>