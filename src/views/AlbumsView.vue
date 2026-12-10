<script setup>
import { ref, onMounted } from 'vue'
import AlbumItem from '../components/AlbumItem.vue'

// API-adress
const apiUrl = 'https://backend-ramverk.onrender.com/albums'

// Reaktiv data
const albums = ref([])
const title = ref('')
const artist = ref('')
const release_year = ref('')
const owned = ref(true)

const errorMessage = ref('')
const successMessage = ref('')

// Hämta alla album
async function getAlbums() {
  try {
    const response = await fetch(apiUrl)

    if (!response.ok) {
      throw new Error('Kunde inte hämta album.')
    }

    albums.value = await response.json()

  } catch (error) {
    errorMessage.value = error.message
  }
}

// Lägg till album
async function addAlbum() {
  errorMessage.value = ''
  successMessage.value = ''

  try {
    const response = await fetch(apiUrl, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        title: title.value,
        artist: artist.value,
        release_year: Number(release_year.value),
        owned: owned.value
      })
    })

    if (!response.ok) {
      throw new Error('Kunde inte lägga till album.')
    }

    // Töm formuläret
    title.value = ''
    artist.value = ''
    release_year.value = ''
    owned.value = true

    successMessage.value = 'Albumet har lagts till!'

    // Hämta albumlistan på nytt
    await getAlbums()

  } catch (error) {
    errorMessage.value = error.message
  }
}

// Radera album
async function deleteAlbum(id) {
  errorMessage.value = ''
  successMessage.value = ''

  try {
    const response = await fetch(`${apiUrl}/${id}`, {
      method: 'DELETE'
    })

    if (!response.ok) {
      throw new Error('Kunde inte radera album.')
    }

    successMessage.value = 'Albumet har raderats!'

    // Hämta albumlistan på nytt
    await getAlbums()

  } catch (error) {
    errorMessage.value = error.message
  }
}

// Hämta album när sidan öppnas
onMounted(() => {
  getAlbums()
})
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

    <p v-if="successMessage" class="success">
      {{ successMessage }}
    </p>

    <p v-if="errorMessage" class="error">
      {{ errorMessage }}
    </p>

    <section>
      <h2>Alla album</h2>

      <p v-if="albums.length === 0">
        Det finns inga album i samlingen ännu.
      </p>

      <AlbumItem
        v-for="album in albums"
        :key="album.id"
        :album="album"
        @delete-album="deleteAlbum"
      />

    </section>
  </div>
</template>

<style scoped>
.albums-page {
  max-width: 800px;
  margin: 40px auto;
  padding: 20px;
}

h1 {
  text-align: center;
  margin-bottom: 30px;
}

form {
  display: flex;
  flex-direction: column;
  gap: 10px;
  background-color: white;
  padding: 20px;
  border-radius: 6px;
  margin-bottom: 40px;
}

input,
select {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
}

button {
  background-color: #333;
  color: white;
  padding: 12px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #555;
}

.success {
  color: green;
}

.error {
  color: red;
}

@media (max-width: 600px) {
  .albums-page {
    padding: 15px;
    margin: 20px auto;
  }
}
</style>