<script setup lang="ts">
type Social = {
  label: string
  url: string
  icon: string
}

const socials: Social[] = [
  { label: 'Instagram', url: 'https://instagram.com/ryandampf', icon: 'mdi-instagram' },
  { label: 'YouTube', url: 'https://youtube.com/@ryandampf', icon: 'mdi-youtube' },
  { label: 'TikTok', url: 'https://tiktok.com/@ryandampf', icon: 'mdi-music-note' },
]
</script>

<template>
  <div class="d-flex justify-center ga-2">
    <v-btn
      v-for="social in socials"
      :key="social.label"
      :href="social.url"
      :aria-label="social.label"
      :icon="social.icon"
      target="_blank"
      rel="noopener noreferrer"
      variant="text"
      size="large"
    />
  </div>
</template>
