<script setup>
defineProps({
  album: Object
})

const emit = defineEmits(['delete-album'])
</script>

<template>
  <div class="album">
    <div>
      <h3>{{ album.title }}</h3>
      <p>Artist: {{ album.artist }}</p>
      <p>Utgivningsår: {{ album.release_year }}</p>
      <p>{{ album.owned ? 'Ägs' : 'Önskas' }}</p>
    </div>

    <button @click="emit('delete-album', album.id)">
      Radera
    </button>
  </div>
</template>