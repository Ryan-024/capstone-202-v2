<script setup lang="ts">
import { onMounted } from 'vue'
import { useTheme } from 'vuetify'
import LinkButton from '@/components/LinkButton.vue'
import SocialIcons from '@/components/SocialIcons.vue'

type LinkItem = {
  label: string
  url: string
  icon: string
}

const links: LinkItem[] = [
  { label: 'Portfolio', url: 'https://ryandampf.com', icon: 'mdi-briefcase-outline' },
  { label: 'LinkedIn', url: 'https://linkedin.com/in/ryandampf', icon: 'mdi-linkedin' },
  { label: 'Email', url: 'mailto:hello@ryandampf.com', icon: 'mdi-email-outline' },
]

const theme = useTheme()

function applyTheme(next: 'dark' | 'light') {
  theme.global.name.value = next
  localStorage.setItem('theme', next)
}

function toggleTheme() {
  applyTheme(theme.global.current.value.dark ? 'light' : 'dark')
}

onMounted(() => {
  const saved = localStorage.getItem('theme') as 'dark' | 'light' | null
  applyTheme(saved ?? 'dark')
})
</script>

<template>
  <v-container class="fill-height" fluid>
    <v-row justify="center" align="center" no-gutters class="w-100">
      <v-col cols="12" sm="8" md="6" lg="4">
        <v-card class="pa-6 text-center" rounded="lg">
          <div class="d-flex justify-end">
            <v-btn
              icon
              variant="text"
              :aria-label="`Switch to ${theme.global.current.value.dark ? 'light' : 'dark'} mode`"
              @click="toggleTheme"
            >
              <v-icon>{{
                theme.global.current.value.dark ? 'mdi-weather-sunny' : 'mdi-weather-night'
              }}</v-icon>
            </v-btn>
          </div>

          <v-avatar size="120" color="primary" class="mb-4">
            <v-icon size="64">mdi-account</v-icon>
          </v-avatar>

          <h1 class="text-h4 mb-2">Ryan Dampf</h1>
          <p class="text-body-2 text-medium-emphasis mb-6">
            Designer &amp; developer crafting playful digital things.
          </p>

          <div class="d-flex flex-column ga-3">
            <LinkButton
              v-for="link in links"
              :key="link.label"
              :label="link.label"
              :url="link.url"
              :icon="link.icon"
            />
          </div>

          <SocialIcons class="mt-6" />
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>
