<script setup>
</script>

<template>
  <div class="bg-white min-h-screen flex flex-col">

    <!-- Header -->
    <header class="bg-sky-400 shadow-md">
      <div class="container mx-auto px-6 py-4 flex justify-between items-center">
        <h1 class="text-2xl font-bold text-gray-600">Miizu Drop</h1>
        <nav class="space-x-6">
          <a href="/" class="text-gray-600 hover:text-gray-900">Home</a>
          <a href="/products" class="text-gray-600 hover:text-gray-900">Shop</a>
          <a href="/about" class="text-gray-600 hover:text-gray-900">About</a>
          <a href="/contact" class="text-gray-600 hover:text-gray-900">Contact</a>
        </nav>
      </div>
    </header>

    <!-- Page Content -->
    <main class="flex-1">
      <slot />
    </main>

    <!-- Footer -->
    <footer class="bg-sky-800 text-white py-6">
      <div class="container mx-auto px-6 flex justify-between items-center">
        <p>&copy; 1984 Miizu. All rights reserved.</p>
      </div>
    </footer>

  </div>
</template>
