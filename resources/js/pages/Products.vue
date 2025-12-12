<script setup>
import PageLayout from '@/layouts/PageLayout.vue'
import ProductCard from '@/components/ProductCard.vue'

const products = [
    {
        image: "/images/bottle-glass.jpg",
        name: "Miizu Bottle",
        price: 29.99,
        description: "Elegant glass bottle for a premium water experience."
    },
    {
        image: "/images/bottle-plastic.jpg",
        name: "Miizu Plastic",
        price: 19.99,
        description: "A cheap, yet convenient form of water transportation."
    },
    {
        image: "/images/cup.jpg",
        name: "Miizu Cup",
        price: 69.99,
        description: "Yes, we will deliver water in a glass cup."
    },
    {
        image: "/images/mug.jpg",
        name: "Miizu Mug",
        price: 79.99,
        description: "A nice handle for an easy sipping water experience"
    },
    {
        image: "/images/hose.jpg",
        name: "Miizu Hose",
        price: 129.99,
        description: "Satiate your thirst with a full power torrent of water directly into your mouth."
    },
    {
        image: "/images/pool.jpg",
        name: "Miizu Pool",
        price: 159.99,
        description: "An inflatable pool filled with drinkable, and refreshing Miizu water."
    },
    {
        image: "/images/man.jpg",
        name: "Miizu Man",
        price: 259.99,
        description: "We will send a man to pour water directly into your mouth."
    },
    {
        image: "/images/woman.jpg",
        name: "Miizu Woman",
        price: 259.99,
        description: "We will send a woman to pour water directly into your mouth."
    },
    {
        image: "/images/hands.jpg",
        name: "Miizu Hands",
        price: 799.99,
        description: "A trained professional will cup their hands with water and deliver it you, no spills!"
    },
    {
        image: "/images/rain.jpg",
        name: "Miizu Rain",
        price: "120,999.99",
        description: "24 hours of drinkable Miizu water raining at your location!"
    },
    {
        image: "/images/dam.jpg",
        name: "Miizu Dam",
        price: "67,000,000,009.99",
        description: "An actual dam built near your home to ensure a constant supply of fresh Miizu water."
    },
    {
        image: "/images/klein.jpg",
        name: "Miizu Klein",
        price: "42,000,000,000,000,000.99",
        description: "This 4 dimensional bottle should not even be possible within our 3 dimensional constraints, but we will do it!"
    },
]
</script>

<template>
    <PageLayout>
        <div class="bg-sky-200">
            <!-- Hero Section -->
            <section class="max-w-4xl mx-auto text-center mb-8">
                <h1 class="text-5xl font-extrabold text-gray-900 pt-10">
                    Miizu Products
                </h1>

                <p class="mt-6 text-lg text-gray-600 leading-relaxed">
                    Explore our premium selection of water products designed to bring you
                    freshness, luxury, and reliability every day.
                </p>
            </section>

            <!-- Products Grid -->
            <section id="shop" class="container mx-auto px-6 py-16">
                <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                    <ProductCard v-for="(product, index) in products" :key="index" :image="product.image"
                        :name="product.name" :price="product.price" :description="product.description" />
                </div>
            </section>
        </div>
    </PageLayout>
</template>