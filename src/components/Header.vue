<script setup>
</script>

<template>
  <header>
    <nav>
      <RouterLink to="/">Hem</RouterLink>
      <RouterLink to="/albums">Albumsamling</RouterLink>
      <RouterLink to="/om-projektet">Om projektet</RouterLink>
    </nav>
  </header>
</template>

<style scoped>
header {
  background-color: #222;
  padding: 20px;
}

nav {
  display: flex;
  justify-content: center;
  gap: 30px;
  flex-wrap: wrap;
}

nav a {
  color: white;
  text-decoration: none;
  font-weight: bold;
}

nav a:hover {
  color: #d4a373;
}

nav a.router-link-active {
  color: #d4a373;
}

@media (max-width: 500px) {
  nav {
    gap: 15px;
  }
}
</style>