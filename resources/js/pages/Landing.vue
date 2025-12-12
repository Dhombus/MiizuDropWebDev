<script setup>
import PageLayout from '@/layouts/PageLayout.vue'
import FeatureCard from '@/components/FeatureCard.vue'

const products = [
  {
    image: "/images/bottle-glass.jpg",
    name: "Miizu Bottle",
    price: 29.99
  },
  {
    image: "/images/cup.jpg",
    name: "Miizu Cup",
    price: 49.99
  },
  {
    image: "/images/bottle-plastic.jpg",
    name: "Miizu Plastic",
    price: 19.99
  },
]
</script>

<template>
  <PageLayout>
    <!-- Hero Section -->
    <section class="bg-gray-200 flex-1">
      <div class="container mx-auto px-6 py-20 text-center">
        <h2 class="text-4xl font-extrabold text-gray-800 mb-4">
          The Best Refreshments Delivered to Your Doorstep
        </h2>
        <p class="text-gray-600 mb-8">
          Shop the finest selection of water experiences with Miizu Drop.
        </p>
        <a href="/products" class="bg-indigo-600 text-white px-6 py-3 rounded-lg hover:bg-indigo-700">
          Start Shopping
        </a>
      </div>
    </section>

    <div class="bg-sky-200">
      <!-- Featured Products -->
      <section id="shop" class="container mx-auto px-6 py-16">
        <h3 class="text-2xl font-bold text-gray-600 mb-8">Featured Products</h3>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <FeatureCard v-for="(product, index) in products" :key="index" :image="product.image" :name="product.name"
            :price="product.price" />
        </div>
      </section>
    </div>
  </PageLayout>
</template>
