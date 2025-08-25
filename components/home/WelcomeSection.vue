<template>
  <section class="relative min-h-screen flex items-center justify-center overflow-hidden">
    <!-- Video background - using absolute positioning within the section -->
    <div class="absolute top-0 left-0 w-full h-full z-0">
      <video 
        autoplay 
        muted 
        loop 
        playsinline
        class="object-cover w-full h-full"
      >
        <source src="@/assets/images/landing.mp4" type="video/mp4">
        Your browser does not support the video tag.
      </video>
      <!-- Overlay to improve text readability -->
      <div class="absolute inset-0 bg-black bg-opacity-40"></div>
    </div>
    
    <!-- Content -->
    <div class="relative z-10 text-center px-4 sm:px-6 lg:px-8 py-16 max-w-7xl mx-auto">
      <h1 class="text-5xl md:text-6xl font-extrabold text-white tracking-tight">
        Welcome to <span class="text-yellow-400">Doc2Doc</span>
      </h1>
      <p class="mt-6 max-w-2xl mx-auto text-xl text-blue-50 font-medium">
        Physician-powered remote clinical assistants who handle your notes, inbox,
        and follow-ups — so you can get back to medicine.
      </p>
      <!-- CTA button that navigates to contact page -->
      <div class="mt-10">
        <button 
          @click="$router.push('/contact')" 
          class="bg-yellow-500 hover:bg-yellow-400 text-blue-900 font-bold py-3 px-8 rounded-full text-lg transition-all duration-300 transform hover:scale-105 shadow-lg"
        >
          Book a Demo
        </button>
      </div>
    </div>
    
    <!-- Scroll indicator -->
    <div class="absolute bottom-10 left-1/2 transform -translate-x-1/2 z-10 animate-bounce">
      <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path>
      </svg>
    </div>
  </section>
</template>

<script>
export default {
  name: 'WelcomeSection'
}
</script>

<style scoped>
.min-h-screen {
  min-height: 100vh;
}

.animate-bounce {
  animation: bounce 2s infinite;
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateY(0) translateX(-50%);
  }
  40% {
    transform: translateY(-30px) translateX(-50%);
  }
  60% {
    transform: translateY(-15px) translateX(-50%);
  }
}
</style>