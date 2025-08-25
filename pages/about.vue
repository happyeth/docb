<template>
  <div class="bg-white">
    <AboutHeroSection />
    <AboutStorySection />
    <AboutValuesSection />
    <AboutTeamSection />
    <AboutCtaSection />
  </div>
</template>

<script>
import AboutHeroSection from '@/components/about/HeroSection.vue'
import AboutStorySection from '@/components/about/StorySection.vue'
import AboutValuesSection from '@/components/about/ValuesSection.vue'
import AboutTeamSection from '@/components/about/TeamSection.vue'
import AboutCtaSection from '@/components/about/AboutCtaSection.vue'

export default {
  name: 'AboutPage',
  components: {
    AboutHeroSection,
    AboutStorySection,
    AboutValuesSection,
    AboutTeamSection,
    AboutCtaSection
  }
}
</script>

<style>
.bg-blue-900 {
  background-color: #1e3a8a;
}
.bg-blue-100 {
  background-color: #dbeafe;
}
.text-blue-900 {
  color: #1e3a8a;
}
.text-blue-100 {
  color: #dbeafe;
}
.bg-yellow-400 {
  background-color: #facc15;
}
.text-yellow-400 {
  color: #facc15;
}
.text-yellow-600 {
  color: #ca8a04;
}
</style>