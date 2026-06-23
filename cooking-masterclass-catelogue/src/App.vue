<script setup>
import { ref, computed } from 'vue'

const wishlistedIds = ref([])

const courses = ref([
  {
    id: 1,
    title: 'Street Food Safari: Tacos & Quesadillas',
    chef: 'Chef Manie',
    level: 'Beginner',
    price: 200,
    available: true
  },
  {
    id: 2,
    title: 'Tapas Tonight: Spanish Small Plates',
    chef: 'Chef Gys',
    level: 'Intermediate',
    price: 600,
    available: false
  },
  {
    id: 3,
    title: 'Molecular Gastronomy: Science Meets Flavor',
    chef: 'Chef Nurse',
    level: 'Advanced',
    price: 750,
    available: true
  }
])

const wishlistCount = computed(() => wishlistedIds.value.length)

const isWishlisted = (id) => wishlistedIds.value.includes(id)

const toggleWishlist = (id) => {
  if (isWishlisted(id)) {
    wishlistedIds.value = wishlistedIds.value.filter(itemId => itemId !== id)
  } else {
    wishlistedIds.value.push(id)
  }
}
</script>

<template>
  <div class="app-container">
    <header class="main-header">
      <h1>The Cook-Out Catalogue</h1>
      <div class="wishlist-badge">
        Wishlist: <span>{{ wishlistCount }}</span>
      </div>
    </header>

    <main class="catalogue-container">
      <h2>Top Rated Chefs</h2>
      
      <div class="course-grid">
        <div 
          v-for="course in courses" 
          :key="course.id" 
          class="course-card"
          :class="{ 'sold-out-card': !course.available }"
        >
          <h3>{{ course.title }}</h3>
          <p><strong>Chef:</strong> {{ course.chef }}</p>
          <p><strong>Level:</strong> {{ course.level }}</p>
          <p><strong>Price:</strong> R{{ course.price }}</p>
          
          <div v-if="!course.available" class="sold-out-status">
            Sold Out
          </div>

          <button 
            :disabled="!course.available"
            @click="toggleWishlist(course.id)"
            class="action-btn"
            :class="{ 'saved-btn': isWishlisted(course.id) && course.available }"
          >
            <template v-if="!course.available">Unavailable</template>
            <template v-else-if="isWishlisted(course.id)">Remove from Wishlist</template>
            <template v-else>Save to Wishlist</template>
          </button>
        </div>
      </div>
    </main>
  </div>
</template>

<style scoped>
.app-container {
  font-family: sans-serif;
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  color: #333;
}

.main-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 2px solid #eaeaea;
  padding-bottom: 20px;
  margin-bottom: 30px;
  gap: 20px;
  flex-wrap: wrap;
}

.wishlist-badge {
  font-size: 1.2rem;
  background-color: #fff0f0;
  padding: 10px 20px;
  border-radius: 20px;
  border: 1px solid #ffccd5;
  font-weight: bold;
  white-space: nowrap;
}

.course-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.course-card {
  border: 1px solid #ddd;
  border-radius: 8px;
  padding: 20px;
  background-color: #fff;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.sold-out-card {
  opacity: 0.6;
  background-color: #f9f9f9;
}

.sold-out-status {
  color: #d9534f;
  font-weight: bold;
  margin-bottom: 15px;
}

.action-btn {
  background-color: #0076df;
  color: white;
  border: none;
  padding: 10px 15px;
  border-radius: 4px;
  cursor: pointer;
  width: 100%;
  font-weight: bold;
  transition: background-color 0.2s ease;
}

.action-btn.saved-btn {
  background-color: #e04f5f;
}

.action-btn:disabled {
  background-color: #ccc;
  cursor: not-allowed;
}
</style>