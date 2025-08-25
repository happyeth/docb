<template>
  <section class="py-20 bg-white">
    <div class="max-w-7xl mx-auto px-6 lg:px-8">
      <div class="text-center mb-16">
        <h2 class="text-3xl font-bold text-blue-900 sm:text-4xl mb-6">Our Leadership</h2>
        <div class="h-1 w-20 bg-yellow-500 mx-auto"></div>
        <p class="text-gray-600 max-w-2xl mx-auto mt-6">
          Meet the physician leaders driving innovation at Doc2Doc
        </p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-2 gap-8 max-w-2xl mx-auto">
        <!-- Dr. Abel Elias -->
        <div class="bg-white rounded-xl overflow-hidden shadow-md hover:shadow-xl transition-all">
          <div class="w-full h-64 bg-blue-100 flex items-center justify-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-32 w-32 text-blue-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
            </svg>
          </div>
          <div class="p-6">
            <h3 class="text-lg font-semibold text-blue-900">Dr. Abel Elias</h3>
            <p class="text-sm text-yellow-600 mb-2">Founder & CEO</p>
            <p class="text-sm text-gray-500">Physician entrepreneur leading innovation in healthcare technology.</p>
            <div class="mt-4 flex space-x-3">
              <a href="#" class="text-blue-400 hover:text-yellow-600">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-5 h-5">
                  <path d="M20.5 2h-17A1.5 1.5 0 002 3.5v17A1.5 1.5 0 003.5 22h17a1.5 1.5 0 001.5-1.5v-17A1.5 1.5 0 0020.5 2zM8 19H5v-9h3zM6.5 8.25A1.75 1.75 0 118.3 6.5a1.78 1.78 0 01-1.8 1.75zM19 19h-3v-4.74c0-1.42-.6-1.93-1.38-1.93A1.74 1.74 0 0013 14.19V19h-3v-9h2.9v1.3a3.11 3.11 0 012.7-1.4c1.55 0 3.36.86 3.36 3.66z"/>
                </svg>
              </a>
            </div>
          </div>
        </div>

        <!-- Dr. Edilawit -->
        <div class="bg-white rounded-xl overflow-hidden shadow-md hover:shadow-xl transition-all">
          <div class="w-full h-64 bg-blue-100 flex items-center justify-center">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-32 w-32 text-blue-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />
            </svg>
          </div>
          <div class="p-6">
            <h3 class="text-lg font-semibold text-blue-900">Dr. Edilawit</h3>
            <p class="text-sm text-yellow-600 mb-2">Medical Director</p>
            <p class="text-sm text-gray-500">Talented physician overseeing clinical operations and patient care.</p>
            <div class="mt-4 flex space-x-3">
              <a href="#" class="text-blue-400 hover:text-yellow-600">
                <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-5 h-5">
                  <path d="M20.5 2h-17A1.5 1.5 0 002 3.5v17A1.5 1.5 0 003.5 22h17a1.5 1.5 0 001.5-1.5v-17A1.5 1.5 0 0020.5 2zM8 19H5v-9h3zM6.5 8.25A1.75 1.75 0 118.3 6.5a1.78 1.78 0 01-1.8 1.75zM19 19h-3v-4.74c0-1.42-.6-1.93-1.38-1.93A1.74 1.74 0 0013 14.19V19h-3v-9h2.9v1.3a3.11 3.11 0 012.7-1.4c1.55 0 3.36.86 3.36 3.66z"/>
                </svg>
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'AboutTeamSection'
}
</script>