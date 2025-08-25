<template>
  <section class="py-20 bg-gradient-to-b from-blue-50 to-white">
    <div class="max-w-7xl mx-auto px-6 lg:px-8">
      <div class="text-center mb-16">
        <h2 class="text-3xl font-bold text-blue-900 sm:text-4xl mb-6">
          Simple, Transparent Pricing
        </h2>
        <p class="text-xl text-gray-600 max-w-3xl mx-auto">
          Choose the plan that works best for your practice
        </p>
        <div class="h-1 w-20 bg-yellow-500 mx-auto mt-6"></div>
      </div>

      <div class="grid md:grid-cols-3 gap-8">
        <!-- Starter Plan -->
        <div class="bg-white rounded-xl shadow-lg overflow-hidden border-2 border-blue-200">
          <div class="px-6 py-8">
            <h3 class="text-2xl font-bold text-blue-900 mb-2">Starter Plan</h3>
            <p class="text-gray-600 mb-6">Perfect for individual practitioners</p>
            <div class="mb-6">
              <span class="text-4xl font-bold text-blue-900">$750</span>
              <span class="block text-gray-600">per month per provider</span>
            </div>
            <ul class="space-y-3 mb-8">
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-green-500 mt-0.5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>Live scribing (real-time or asynchronous)</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-green-500 mt-0.5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>Inbox support</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-green-500 mt-0.5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>HIPAA compliant</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-green-500 mt-0.5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>Physician-trained assistants</span>
              </li>
            </ul>
          </div>
          <div class="px-6 pb-8">
            <button 
              @click="$router.push('/contact')" 
              class="w-full px-6 py-3 font-semibold border-2 border-blue-900 text-blue-900 hover:bg-blue-50 rounded-lg transition-colors"
            >
              Get Started
            </button>
          </div>
        </div>

        <!-- Pro Plan (Most Popular) -->
        <div class="bg-white rounded-xl shadow-2xl overflow-hidden border-2 border-yellow-400 transform scale-105 z-10">
          <div class="bg-yellow-400 text-blue-900 px-4 py-2 text-center font-bold">
            MOST POPULAR
          </div>
          <div class="px-6 py-8">
            <h3 class="text-2xl font-bold text-blue-900 mb-2">Pro Plan</h3>
            <p class="text-gray-600 mb-6">Complete administrative support</p>
            <div class="mb-6">
              <span class="text-4xl font-bold text-blue-900">$1,250</span>
              <span class="block text-gray-600">per month per provider</span>
            </div>
            <ul class="space-y-3 mb-8">
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-green-500 mt-0.5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>Everything in Starter Plan</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-green-500 mt-0.5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>Labs & imaging follow-up</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-green-500 mt-0.5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>Task management</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-green-500 mt-0.5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>Priority support</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-green-500 mt-0.5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>AI review & proofing</span>
              </li>
            </ul>
          </div>
          <div class="px-6 pb-8">
            <button 
              @click="$router.push('/contact')" 
              class="w-full px-6 py-3 font-semibold bg-blue-900 text-white hover:bg-blue-800 shadow-lg rounded-lg transition-colors"
            >
              Get Started
            </button>
          </div>
        </div>

        <!-- Enterprise Plan -->
        <div class="bg-white rounded-xl shadow-lg overflow-hidden border-2 border-blue-200">
          <div class="px-6 py-8">
            <h3 class="text-2xl font-bold text-blue-900 mb-2">Enterprise</h3>
            <p class="text-gray-600 mb-6">For groups & health systems</p>
            <div class="mb-6">
              <span class="text-4xl font-bold text-blue-900">Custom</span>
              <span class="block text-gray-600">pricing for groups & systems</span>
            </div>
            <ul class="space-y-3 mb-8">
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-green-500 mt-0.5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>Everything in Pro Plan</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-green-500 mt-0.5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>Customized workflow solutions</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-green-500 mt-0.5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>Dedicated account manager</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-green-500 mt-0.5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>Bulk discount pricing</span>
              </li>
              <li class="flex items-start">
                <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5 text-green-500 mt-0.5 mr-2" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7" />
                </svg>
                <span>API integration options</span>
              </li>
            </ul>
          </div>
          <div class="px-6 pb-8">
            <button 
              @click="$router.push('/contact')" 
              class="w-full px-6 py-3 font-semibold border-2 border-blue-900 text-blue-900 hover:bg-blue-50 rounded-lg transition-colors"
            >
              Contact Sales
            </button>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
export default {
  name: 'PricingSection'
}
</script>