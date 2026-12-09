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

<h2>Lägg till album</h2>

<form @submit.prevent="addAlbum">

  <label for="title">Albumtitel</label>
  <input
    id="title"
    v-model="title"
    type="text"
    required
  >

  <label for="artist">Artist</label>
  <input
    id="artist"
    v-model="artist"
    type="text"
    required
  >

  <label for="year">Utgivningsår</label>
  <input
    id="year"
    v-model="release_year"
    type="number"
    required
  >

  <label for="owned">Äger jag albumet?</label>
  <select id="owned" v-model="owned">
    <option :value="true">Ja</option>
    <option :value="false">Nej</option>
  </select>

  <button type="submit">Lägg till album</button>

</form>

    <section>
      <h2>Alla album</h2>

<p v-if="albums.length === 0">
  Det finns inga album i samlingen ännu.
</p>

<AlbumItem
  v-for="album in albums"
  :key="album.id"
  :album="album"
/>

    </section>
  </div>
</template>