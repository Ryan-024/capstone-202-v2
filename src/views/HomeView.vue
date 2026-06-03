<script setup lang="ts">
import { onMounted, ref } from 'vue'

type LinkItem = {
  label: string
  href: string
  icon: string
}

const links: LinkItem[] = [
  { label: 'Portfolio', href: 'https://ryandampf.com', icon: '◆' },
  { label: 'Dribbble', href: 'https://dribbble.com/ryandampf', icon: '●' },
  { label: 'LinkedIn', href: 'https://linkedin.com/in/ryandampf', icon: '▮' },
  { label: 'Email', href: 'mailto:hello@ryandampf.com', icon: '✉' },
]

const theme = ref<'dark' | 'light'>('dark')

function applyTheme(next: 'dark' | 'light') {
  theme.value = next
  document.documentElement.dataset.theme = next
  localStorage.setItem('theme', next)
}

function toggleTheme() {
  applyTheme(theme.value === 'dark' ? 'light' : 'dark')
}

onMounted(() => {
  const saved = localStorage.getItem('theme') as 'dark' | 'light' | null
  applyTheme(saved ?? 'dark')
})
</script>

<template>
  <main class="page">
    <button
      class="theme-toggle"
      type="button"
      :aria-label="`Switch to ${theme === 'dark' ? 'light' : 'dark'} mode`"
      @click="toggleTheme"
    >
      {{ theme === 'dark' ? '☀' : '☾' }}
    </button>

    <section class="card">
      <div class="avatar" aria-hidden="true"></div>
      <h1 class="name">Ryan Dampf</h1>
      <p class="tagline">Designer &amp; developer crafting playful digital things.</p>

      <ul class="links">
        <li v-for="link in links" :key="link.label">
          <a class="link" :href="link.href" target="_blank" rel="noopener noreferrer">
            <span class="link-icon" aria-hidden="true">{{ link.icon }}</span>
            <span class="link-label">{{ link.label }}</span>
            <span class="link-arrow" aria-hidden="true">→</span>
          </a>
        </li>
      </ul>
    </section>
  </main>
</template>

<style scoped>
.page {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem 1rem;
  position: relative;
}

.theme-toggle {
  position: absolute;
  top: 1.25rem;
  right: 1.25rem;
  width: 2.5rem;
  height: 2.5rem;
  border-radius: 50%;
  border: 1px solid var(--border);
  background: var(--surface);
  color: var(--text);
  font-size: 1.1rem;
  cursor: pointer;
  display: grid;
  place-items: center;
  transition: transform 0.2s ease, background 0.2s ease;
}

.theme-toggle:hover {
  transform: rotate(20deg) scale(1.05);
}

.card {
  width: 100%;
  max-width: 480px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: 1rem;
}

.avatar {
  width: 120px;
  height: 120px;
  margin-bottom: 0.5rem;
  background: linear-gradient(135deg, var(--accent), #ffb27a);
  clip-path: polygon(50% 0%, 100% 100%, 0% 100%);
  filter: drop-shadow(0 8px 16px rgba(255, 120, 73, 0.25));
}

.name {
  font-size: 2.25rem;
  letter-spacing: 0.02em;
}

.tagline {
  color: var(--muted);
  margin-bottom: 1rem;
  font-family: system-ui, sans-serif;
  font-size: 0.95rem;
}

.links {
  list-style: none;
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.link {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  width: 100%;
  padding: 0.95rem 1.1rem;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 14px;
  color: var(--text);
  font-size: 1.1rem;
  letter-spacing: 0.02em;
  transition: transform 0.2s ease, background 0.2s ease, border-color 0.2s ease,
    box-shadow 0.2s ease;
}

.link-icon {
  color: var(--accent);
  font-size: 1rem;
}

.link-label {
  flex: 1;
  text-align: left;
}

.link-arrow {
  opacity: 0;
  transform: translateX(-6px);
  transition: opacity 0.2s ease, transform 0.2s ease;
}

.link:hover {
  transform: translateY(-2px);
  border-color: var(--accent);
  box-shadow: 0 10px 24px rgba(255, 120, 73, 0.15);
}

.link:hover .link-arrow {
  opacity: 1;
  transform: translateX(0);
}

.link:active {
  transform: translateY(0);
}
</style>
