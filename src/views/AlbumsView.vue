<script setup>
import { ref } from 'vue'
import AlbumItem from '../components/AlbumItem.vue'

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