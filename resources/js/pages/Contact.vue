<script setup>
    import PageLayout from '@/layouts/PageLayout.vue'
</script>

<template>
    <PageLayout>

        <div class="bg-sky-200 min-h-screen py-12 px-6">
            <!-- Hero Section -->
        <section class="max-w-4xl mx-auto text-center mb-16">
            <h1 class="text-5xl font-extrabold text-gray-900 pt-10">
                Contact Us
            </h1>

            <p class="mt-6 text-lg text-gray-600 leading-relaxed">
                We’d love to hear from you! Whether you have questions, feedback, or need support, 
                our team is here to help. Reach out to us anytime and we’ll get back to you promptly.
            </p>
        </section>

        <!-- Contact Information Section -->
        <section class="max-w-4xl mx-auto grid grid-cols-1 md:grid-cols-2 gap-8 mb-20">
            <div class="bg-white rounded-xl shadow p-8">
                <h2 class="text-2xl text-black font-semibold mb-4">Our Office</h2>
                <p class="text-gray-600">
                    450 Water Street<br>
                    Vilhelm, Mon Lageou, Luxembourg<br>
                    4024
                </p>
            </div>

            <div class="bg-white rounded-xl shadow p-8">
                <h2 class="text-2xl text-black font-semibold mb-4">Get in Touch</h2>
                <ul class="space-y-2 text-gray-600">
                    <li>Phone: +63 912 345 6789</li>
                    <li>Email: support@miizuwater.com</li>
                    <li>Website: www.miizuwater.com</li>
                </ul>
            </div>
        </section>

        <!-- Contact Form Section -->
        <section class="max-w-4xl mx-auto mb-20">
            <h2 class="text-black text-3xl font-bold mb-8 text-center">Send Us a Message</h2>

            <form class="bg-white rounded-xl shadow p-8 space-y-6">
                <div>
                    <label class="block text-gray-700 font-medium mb-2">Name</label>
                    <input 
                        type="text" 
                        class="w-full border border-gray-300 rounded-lg p-3 focus:outline-none focus:ring-2 focus:ring-blue-500"
                        placeholder="Your Name"
                    >
                </div>

                <div>
                    <label class="block text-gray-700 font-medium mb-2">Email</label>
                    <input 
                        type="email" 
                        class="w-full border border-gray-300 rounded-lg p-3 focus:outline-none focus:ring-2 focus:ring-blue-500"
                        placeholder="Your Email"
                    >
                </div>

                <div>
                    <label class="block text-gray-700 font-medium mb-2">Message</label>
                    <textarea 
                        rows="5"
                        class="w-full border border-gray-300 rounded-lg p-3 focus:outline-none focus:ring-2 focus:ring-blue-500"
                        placeholder="Your Message"
                    ></textarea>
                </div>

                <button 
                    type="submit" 
                    class="w-full bg-blue-500 text-white font-semibold py-3 rounded-lg hover:bg-blue-700 transition"
                >
                    Send Message
                </button>
            </form>
        </section>
        </div>

    </PageLayout>
</template>