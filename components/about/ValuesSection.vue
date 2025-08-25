<template>
  <section class="py-20 bg-gradient-to-br from-blue-50 to-blue-100">
    <div class="max-w-7xl mx-auto px-6 lg:px-8">
      <!-- Header -->
      <div class="text-center mb-16">
        <h2 class="text-3xl font-bold text-blue-900 sm:text-4xl mb-6">Our Story</h2>
        <div class="h-1 w-20 bg-yellow-500 mx-auto"></div>
      </div>

      <!-- Main content -->
      <div class="grid lg:grid-cols-2 gap-12 items-center mb-16">
        <div>
          <p class="text-lg text-gray-700 leading-relaxed mb-6">
            Doc2Doc Health was founded by practicing physicians who know firsthand the burden of
            documentation and inbox overflow.
          </p>
          <p class="text-lg text-gray-700 leading-relaxed mb-6">
            Our team of physician-trained virtual clinical assistants
            works alongside AI scribe technology to deliver accurate, HIPAA-compliant support tailored to
            your specialty.
          </p>
          <p class="text-lg text-gray-700 leading-relaxed">
            From charting and inbox triage to lab follow-ups and task support, we designed Doc2Doc
            Health with one mission: to give doctors back the time and energy to focus on patients.
          </p>
        </div>
        <div class="relative">
          <div class="bg-blue-600 rounded-2xl p-8 text-white shadow-xl transform hover:scale-105 transition-transform duration-300">
            <div class="absolute -top-4 -left-4 h-16 w-16 bg-yellow-400 rounded-full flex items-center justify-center shadow-lg">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-8 w-8 text-blue-900" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4" />
              </svg>
            </div>
            <h3 class="text-2xl font-bold mb-4">Our Mission</h3>
            <p class="text-blue-100">To give doctors back the time and energy to focus on patients by handling the administrative burden that consumes valuable clinical time.</p>
          </div>
        </div>
      </div>

      <!-- Values section -->
      <div class="text-center mb-16">
        <h2 class="text-3xl font-bold text-blue-900 sm:text-4xl mb-6">Our Values</h2>
        <div class="h-1 w-20 bg-yellow-500 mx-auto"></div>
      </div>

      <div class="grid md:grid-cols-3 gap-8">
        <div class="bg-white p-8 rounded-xl shadow-lg border-t-4 border-blue-600 transform hover:-translate-y-2 transition-transform duration-300">
          <div class="h-12 w-12 bg-blue-100 rounded-lg flex items-center justify-center mb-4">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-blue-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
          </div>
          <h3 class="text-xl font-semibold text-blue-900 mb-3">Physician-First</h3>
          <p class="text-gray-600">Everything we do is designed by physicians to solve real clinical workflow challenges.</p>
        </div>
        
        <div class="bg-white p-8 rounded-xl shadow-lg border-t-4 border-yellow-500 transform hover:-translate-y-2 transition-transform duration-300">
          <div class="h-12 w-12 bg-yellow-100 rounded-lg flex items-center justify-center mb-4">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-yellow-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9.663 17h4.673M12 3v1m6.364 1.636l-.707.707M21 12h-1M4 12H3m3.343-5.657l-.707-.707m2.828 9.9a5 5 0 117.072 0l-.548.547A3.374 3.374 0 0014 18.469V19a2 2 0 11-4 0v-.531c0-.895-.356-1.754-.988-2.386l-.548-.547z" />
            </svg>
          </div>
          <h3 class="text-xl font-semibold text-blue-900 mb-3">Innovation</h3>
          <p class="text-gray-600">We constantly evolve our services to meet the changing needs of modern medicine.</p>
        </div>
        
        <div class="bg-white p-8 rounded-xl shadow-lg border-t-4 border-blue-600 transform hover:-translate-y-2 transition-transform duration-300">
          <div class="h-12 w-12 bg-blue-100 rounded-lg flex items-center justify-center mb-4">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 text-blue-600" fill="none" viewBox="0 0 24 24" stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z" />
            </svg>
          </div>
          <h3 class="text-xl font-semibold text-blue-900 mb-3">Patient-Centered</h3>
          <p class="text-gray-600">By supporting physicians, we ultimately improve care for every patient.</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'AboutValuesSection'
}
</script>