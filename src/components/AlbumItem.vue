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

<style scoped>
.album {
  display: flex;
  justify-content: space-between;
  align-items: center;
  background-color: white;
  padding: 20px;
  margin-bottom: 15px;
  border-radius: 6px;
  border-left: 4px solid #d4a373;
}

.album-info {
  flex: 1;
}

h3 {
  margin: 0 0 10px;
  color: #333;
}

p {
  margin: 5px 0;
  color: #666;
}

.status {
  color: #95652f;
  font-weight: bold;
  margin-top: 10px;
}

button {
  background-color: #333;
  color: white;
  padding: 10px 16px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

button:hover {
  background-color: #555;
}

@media (max-width: 500px) {
  .album {
    flex-direction: column;
    align-items: flex-start;
    gap: 15px;
  }

  button {
    width: 100%;
  }
}
</style>