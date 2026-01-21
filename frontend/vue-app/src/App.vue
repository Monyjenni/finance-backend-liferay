<script setup lang="ts">
fetch(`${import.meta.env.VITE_API_BASE_URL}/api/jsonws`)
  .then(res => res.text())
  .then(console.log);
</script>

<template>
  <h1>You did it!</h1>
  <p>
    Visit <a href="https://vuejs.org/" target="_blank" rel="noopener">vuejs.org</a> to read the
    documentation
  </p>
</template>

<style scoped></style>
