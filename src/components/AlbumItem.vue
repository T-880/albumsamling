const emit = defineEmits(['delete-album'])

<script setup>
defineProps({
  album: Object
})
</script>

<template>
  <div class="album">
    <h3>{{ album.title }}</h3>
    <p>Artist: {{ album.artist }}</p>
    <p>Utgivningsår: {{ album.release_year }}</p>
  </div>
</template>