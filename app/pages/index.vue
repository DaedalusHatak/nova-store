<template>
    <div class="container mx-auto py-12">
        <UCard>
            <template #header>
                <h1 class="text-3xl font-bold mb-2">Welcome to Nova Store</h1>
                <p class="text-gray-500">Your one-stop shop for all things awesome!</p>
            </template>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mt-8">
                <UCard v-for="feature in features" :key="feature.title" class="text-center">
                    <UIcon :name="feature.icon" class="text-4xl mb-4 text-primary" />
                    <h2 class="text-xl font-semibold mb-2">{{ feature.title }}</h2>
                    <p class="text-gray-600">{{ feature.description }}</p>
                </UCard>
            </div>
            <template #footer>
                <div class="flex justify-center mt-8">
                    <UButton to="/shop" size="lg" color="primary">Start Shopping</UButton>
                </div>
            </template>
        </UCard>
    </div>
</template>

<script setup>
const features = [
    {
        title: 'Fast Delivery',
        description: 'Get your products delivered quickly and safely.',
        icon: 'i-heroicons-truck',
    },
    {
        title: 'Best Prices',
        description: 'We offer competitive prices on all our products.',
        icon: 'i-heroicons-currency-dollar',
    },
    {
        title: '24/7 Support',
        description: 'Our support team is here to help you anytime.',
        icon: 'i-heroicons-phone',
    },
]
</script>