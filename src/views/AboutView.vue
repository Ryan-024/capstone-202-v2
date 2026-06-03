<script setup lang="ts">
import { RouterLink } from 'vue-router'
</script>

<template>
  <main class="page">
    <section class="about">
      <h1>About</h1>
      <p>
        Hi, I'm Ryan Dampf — a designer and developer focused on thoughtful,
        approachable digital experiences.
      </p>
      <RouterLink to="/" class="back-link">← Back home</RouterLink>
    </section>
  </main>
</template>

<style scoped>
.page {
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 2rem;
}

.about {
  max-width: 36rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

h1 {
  font-size: 2.5rem;
  margin: 0;
}

p {
  line-height: 1.6;
  margin: 0;
}

.back-link {
  margin-top: 1rem;
  color: inherit;
  text-decoration: none;
  border-bottom: 1px solid currentColor;
  align-self: flex-start;
}
</style>
