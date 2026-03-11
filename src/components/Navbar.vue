<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const isMobileOpen = ref(false)

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Experience', href: '#experience' },
  { label: 'Projects', href: '#projects' },
  { label: 'Skills', href: '#skills' },
  { label: 'Contact', href: '#contact' },
]

function getScrollContainer() {
  return document.querySelector('.fullpage') as HTMLElement | null
}

function onContainerScroll() {
  const container = getScrollContainer()
  if (container) {
    isScrolled.value = container.scrollTop > 50
  }
}

function navigateTo(href: string, e: Event) {
  e.preventDefault()
  isMobileOpen.value = false
  const id = href.replace('#', '')
  const el = document.getElementById(id)
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}

function goHome(e: Event) {
  e.preventDefault()
  isMobileOpen.value = false
  const el = document.getElementById('hero')
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' })
  }
}

let observer: MutationObserver | null = null

onMounted(() => {
  const container = getScrollContainer()
  if (container) {
    container.addEventListener('scroll', onContainerScroll, { passive: true })
  } else {
    // Fallback: watch for container to appear
    observer = new MutationObserver(() => {
      const c = getScrollContainer()
      if (c) {
        c.addEventListener('scroll', onContainerScroll, { passive: true })
        observer?.disconnect()
      }
    })
    observer.observe(document.body, { childList: true, subtree: true })
  }
})

onUnmounted(() => {
  const container = getScrollContainer()
  if (container) {
    container.removeEventListener('scroll', onContainerScroll)
  }
  observer?.disconnect()
})
</script>

<template>
  <nav :class="['navbar', { scrolled: isScrolled }]">
    <div class="nav-container">
      <a href="#" class="logo" @click="goHome">
        <span class="logo-bracket">&lt;</span>SM<span class="logo-bracket"> /&gt;</span>
      </a>

      <button
        class="mobile-toggle"
        :class="{ active: isMobileOpen }"
        @click="isMobileOpen = !isMobileOpen"
        aria-label="Toggle menu"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>

      <ul :class="['nav-links', { open: isMobileOpen }]">
        <li v-for="link in navLinks" :key="link.href">
          <a :href="link.href" @click="navigateTo(link.href, $event)">{{ link.label }}</a>
        </li>
        <li>
          <a
            href="/resume.pdf"
            target="_blank"
            class="nav-btn"
          >Resume</a>
        </li>
      </ul>
    </div>
  </nav>
</template>

<style scoped>
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  padding: 20px 24px;
  transition: var(--transition);
}

.navbar.scrolled {
  background: rgba(10, 10, 15, 0.95);
  backdrop-filter: blur(16px);
  padding: 12px 24px;
  border-bottom: 1px solid rgba(100, 255, 218, 0.06);
}

.nav-container {
  max-width: var(--max-width);
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.logo {
  font-family: var(--font-mono);
  font-size: 1.3rem;
  font-weight: 600;
  color: var(--color-primary);
  letter-spacing: 1px;
}

.logo-bracket {
  color: var(--color-secondary);
}

.nav-links {
  list-style: none;
  display: flex;
  align-items: center;
  gap: 32px;
}

.nav-links a {
  font-family: var(--font-mono);
  font-size: 0.85rem;
  color: var(--color-text);
  transition: var(--transition);
  position: relative;
}

.nav-links a:hover {
  color: var(--color-primary);
}

.nav-btn {
  padding: 8px 20px;
  border: 1px solid var(--color-primary);
  border-radius: 4px;
  color: var(--color-primary) !important;
}

.nav-btn:hover {
  background: rgba(100, 255, 218, 0.1);
}

.mobile-toggle {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
}

.mobile-toggle span {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--color-primary);
  transition: var(--transition);
}

.mobile-toggle.active span:nth-child(1) {
  transform: rotate(45deg) translate(5px, 5px);
}
.mobile-toggle.active span:nth-child(2) {
  opacity: 0;
}
.mobile-toggle.active span:nth-child(3) {
  transform: rotate(-45deg) translate(5px, -5px);
}

@media (max-width: 768px) {
  .mobile-toggle {
    display: flex;
  }

  .nav-links {
    position: fixed;
    top: 0;
    right: -100%;
    width: 70%;
    height: 100vh;
    flex-direction: column;
    justify-content: center;
    background: rgba(10, 10, 15, 0.98);
    backdrop-filter: blur(16px);
    transition: right 0.3s ease;
    gap: 24px;
  }

  .nav-links.open {
    right: 0;
  }

  .nav-links a {
    font-size: 1rem;
  }
}
</style>
