<script setup>
const props = defineProps({
  image: String,
  name: String,
  price: [String, Number],
  description: String,
})
</script>

<template>
  <div class="bg-sky-100 shadow-md rounded-lg p-4">
    <div class="w-full aspect-square overflow-hidden rounded mb-4">
      <img :src="image" :alt="name" class="w-full h-full object-cover" />
    </div>

    <h4 class="text-lg font-semibold text-gray-700">{{ name }}</h4>
    <p class="text-gray-600">${{ price }}</p>
    <p class="text-gray-400">{{ description }}</p>

    <button class="mt-4 bg-blue-500 text-white px-4 py-2 rounded hover:bg-blue-700">
      Add to Cart
    </button>
  </div>
</template>
