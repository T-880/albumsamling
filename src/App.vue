<script setup>
import Header from './components/Header.vue'
</script>

<template>
  <Header />

  <main>
    <RouterView />
  </main>
</template>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #f5f5f5;
  color: #222;
}

main {
  min-height: 80vh;
}
</style>