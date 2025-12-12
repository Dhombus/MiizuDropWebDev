<script setup>
import PageLayout from '@/layouts/PageLayout.vue'
</script>

<template>
  <PageLayout>
    <!-- Full-page sky background -->
    <div class="bg-sky-200 min-h-screen w-full flex flex-col">
      
      <!-- Hero Section -->
      <section class="max-w-4xl mx-auto text-center mb-16">
        <h1 class="text-5xl font-extrabold text-gray-900 pt-10">
          About Miizu Drop
        </h1>

        <p class="mt-6 text-lg text-gray-700 leading-relaxed">
          We developed Miizu Drop to deliver our Miizu water products directly to your doorstep with unmatched speed and reliability.
          We are committed to redefining what premium hydration means. 
          Every product we deliver is more than just water it is a testament to our 
          dedication to giving you the best possible hydration experience.
        </p>
      </section>

      <!-- Two-Column Section -->
      <section class="max-w-4xl mx-auto grid grid-cols-1 md:grid-cols-2 gap-8 mb-20">
        
        <!-- Mission -->
        <div class="bg-white rounded-xl shadow p-8">
          <h2 class="text-2xl text-black font-semibold mb-4">Our Mission</h2>
          <p class="text-gray-600 leading-relaxed">
            Our mission is to provide unparalleled hydration experiences through
            innovative water products that combine luxury, convenience, and sustainability.
            We will ensure that every drop of Miizu water you receive is a testament to our dedication
            to quality and customer satisfaction.
          </p>
        </div>

        <!-- Values -->
        <div class="bg-white rounded-xl shadow p-8">
          <h2 class="text-2xl text-black font-semibold mb-4">Our Values</h2>
          <ul class="space-y-3 text-gray-600 leading-relaxed">
            <li><strong>Timeliness:</strong> We value your time and guarantee prompt delivery every time.</li>
            <li><strong>Luxury:</strong> Hydration should feel indulgent — we craft a premium experience in every detail.</li>
            <li><strong>Reliability:</strong> You can trust us to consistently provide products that meet the highest standards.</li>
          </ul>
        </div>
      </section>
    </div>
  </PageLayout>
</template>