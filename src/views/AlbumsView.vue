<script setup>
import { ref, onMounted } from 'vue'
import AlbumItem from '../components/AlbumItem.vue'

// API-adress
const apiUrl = 'https://backend-ramverk.onrender.com/albums'

// Hämta alla album
async function getAlbums() {
  try {
    const response = await fetch(apiUrl)

    if (!response.ok) {
      throw new Error('Kunde inte hämta album.')
    }

    albums.value = await response.json()

  } catch (error) {
    console.error(error)
  }
}

// Hämta album när sidan öppnas
onMounted(() => {
  getAlbums()
})

// Reaktiv data
const albums = ref([])
const title = ref('')
const artist = ref('')
const release_year = ref('')
const owned = ref(true)
</script>

<template>
  <div class="albums-page">
    <h1>Min albumsamling</h1>

    <section>
      <h2>Alla album</h2>
    </section>
  </div>
</template>