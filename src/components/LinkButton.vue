<script setup lang="ts">
defineProps<{
  label: string
  url: string
  icon: string
}>()
</script>

<template>
  <v-btn
    :href="url"
    :prepend-icon="icon"
    target="_blank"
    rel="noopener noreferrer"
    variant="outlined"
    size="large"
    block
  >
    {{ label }}
  </v-btn>
</template>
