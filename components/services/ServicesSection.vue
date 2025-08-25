<template>
  <section class="py-20 bg-blue-50">
    <div class="max-w-7xl mx-auto px-6 lg:px-8">
      <div class="text-center mb-16">
        <h2 class="text-3xl font-bold text-blue-900 sm:text-4xl mb-6">
          Our Core Services
        </h2>
        <div class="h-1 w-20 bg-yellow-500 mx-auto"></div>
      </div>

      <div class="grid md:grid-cols-2 gap-12">
        <!-- Medical Charting -->
        <div class="bg-white p-8 rounded-xl shadow-lg border-t-4 border-blue-600">
          <div class="flex items-center mb-6">
            <div class="h-12 w-12 bg-blue-100 rounded-lg flex items-center justify-center mr-4">
              <DocumentTextIcon class="h-6 w-6 text-blue-600" />
            </div>
            <h3 class="text-2xl font-bold text-blue-900">Medical Charting</h3>
          </div>
          <p class="text-gray-700 mb-6">
            Our scribes will manage your clinical documentation, ensuring every chart is accurate, complete, and up-to-date.
          </p>
          <ul class="space-y-3">
            <li class="flex items-start">
              <div class="flex-shrink-0 mt-1">
                <div class="h-5 w-5 rounded-full bg-yellow-400 flex items-center justify-center">
                  <CheckIcon class="h-3 w-3 text-blue-900" />
                </div>
              </div>
              <p class="ml-3 text-gray-700">Real-time documentation during patient encounters</p>
            </li>
            <li class="flex items-start">
              <div class="flex-shrink-0 mt-1">
                <div class="h-5 w-5 rounded-full bg-yellow-400 flex items-center justify-center">
                  <CheckIcon class="h-3 w-3 text-blue-900" />
                </div>
              </div>
              <p class="ml-3 text-gray-700">Completing all follow-up notes and coding</p>
            </li>
            <li class="flex items-start">
              <div class="flex-shrink-0 mt-1">
                <div class="h-5 w-5 rounded-full bg-yellow-400 flex items-center justify-center">
                  <CheckIcon class="h-3 w-3 text-blue-900" />
                </div>
              </div>
              <p class="ml-3 text-gray-700">Finalizing patient records and visit summaries</p>
            </li>
          </ul>
        </div>

        <!-- Inbox Management -->
        <div class="bg-white p-8 rounded-xl shadow-lg border-t-4 border-yellow-500">
          <div class="flex items-center mb-6">
            <div class="h-12 w-12 bg-yellow-100 rounded-lg flex items-center justify-center mr-4">
              <InboxIcon class="h-6 w-6 text-yellow-600" />
            </div>
            <h3 class="text-2xl font-bold text-blue-900">Inbox Management</h3>
          </div>
          <p class="text-gray-700 mb-6">
            We act as a professional extension of your practice, managing the constant flow of messages and lab results in your EMR inbox.
          </p>
          <ul class="space-y-3">
            <li class="flex items-start">
              <div class="flex-shrink-0 mt-1">
                <div class="h-5 w-5 rounded-full bg-yellow-400 flex items-center justify-center">
                  <CheckIcon class="h-3 w-3 text-blue-900" />
                </div>
              </div>
              <p class="ml-3 text-gray-700">Triaging and prioritizing messages from patients and staff</p>
            </li>
            <li class="flex items-start">
              <div class="flex-shrink-0 mt-1">
                <div class="h-5 w-5 rounded-full bg-yellow-400 flex items-center justify-center">
                  <CheckIcon class="h-3 w-3 text-blue-900" />
                </div>
              </div>
              <p class="ml-3 text-gray-700">Following up on lab results and documenting them in the patient's chart</p>
            </li>
            <li class="flex items-start">
              <div class="flex-shrink-0 mt-1">
                <div class="h-5 w-5 rounded-full bg-yellow-400 flex items-center justify-center">
                  <CheckIcon class="h-3 w-3 text-blue-900" />
                </div>
              </div>
              <p class="ml-3 text-gray-700">Responding to routine patient inquiries and prescription refill requests</p>
            </li>
          </ul>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import { DocumentTextIcon, InboxIcon, CheckIcon } from '@heroicons/vue/24/outline'

export default {
  name: 'ServicesSection',
  components: {
    DocumentTextIcon,
    InboxIcon,
    CheckIcon
  }
}
</script>