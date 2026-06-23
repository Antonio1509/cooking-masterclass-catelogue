<script>

</script>

<template>
    <div class="course-card" :class="{ 'sold-out': !useCounterStore.available }">
        <h3> {{ course.title }}</h3>
        <p><strong>Chef:</strong> {{ course.chef }}</p>
        <p><strong>Level:</strong> {{ course.level }}</p>
        <p><strong>Price:</strong> R{{ course.price }}</p>

        <span v-if="!course.available" class="badge">Sold Out</span>

        <button
        :disabled="!course.available"
        @click="$emit('toggle-wishlist', course.id)"
        >
            {{ course.available ? 'Save to Wishlist': 'unavailable' }}
        </button>
    </div>
</template>