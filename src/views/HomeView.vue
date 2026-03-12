<script setup lang="ts">
import { useHead } from "@unhead/vue";
import { ref, onMounted, onUnmounted } from "vue";

useHead({
  title: "Sutee Mahawisetsin | Software Engineer",
  meta: [
    {
      name: "description",
      content:
        "Full-Stack Software Engineer with 4+ years of experience building scalable web applications with Node.js, Vue, Angular, Go, and Python.",
    },
    { property: "og:title", content: "Sutee Mahawisetsin | Software Engineer" },
    {
      property: "og:description",
      content: "Full-Stack Software Engineer with 4+ years of experience",
    },
  ],
});

const sections = [
  { id: "hero", label: "Home" },
  { id: "about", label: "About" },
  { id: "experience", label: "Experience" },
  { id: "projects", label: "Projects" },
  { id: "skills", label: "Skills" },
  { id: "education", label: "Education" },
  { id: "contact", label: "Contact" },
];

const activeSection = ref("hero");
const slideImages = ref<string[]>([]);
const slideIndex = ref(0);

function openSlide(images: string[]) {
  slideImages.value = images;
  slideIndex.value = 0;
}

function closeSlide() {
  slideImages.value = [];
}

function prevSlide() {
  slideIndex.value =
    (slideIndex.value - 1 + slideImages.value.length) % slideImages.value.length;
}

function nextSlide() {
  slideIndex.value = (slideIndex.value + 1) % slideImages.value.length;
}
const fullpageRef = ref<HTMLElement>();

function scrollToSection(id: string) {
  const el = document.getElementById(id);
  if (el) {
    el.scrollIntoView({ behavior: "smooth" });
  }
}

function onScroll() {
  if (!fullpageRef.value) return;
  const scrollTop = fullpageRef.value.scrollTop;
  const viewportH = window.innerHeight;

  for (let i = sections.length - 1; i >= 0; i--) {
    const el = document.getElementById(sections[i]!.id);
    if (el && el.offsetTop <= scrollTop + viewportH * 0.4) {
      activeSection.value = sections[i]!.id;
      break;
    }
  }
}

let scrollHandler: (() => void) | null = null;

onMounted(() => {
  if (fullpageRef.value) {
    scrollHandler = onScroll;
    fullpageRef.value.addEventListener("scroll", scrollHandler, { passive: true });

    // Intersection Observer with fullpage as root
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting) {
            const id = entry.target.getAttribute("data-animate");
            if (id) observedElements.value.add(id);
          }
        });
      },
      { root: fullpageRef.value, threshold: 0.1 }
    );
    document.querySelectorAll("[data-animate]").forEach((el) => {
      observer.observe(el);
    });
  }
});

onUnmounted(() => {
  if (fullpageRef.value && scrollHandler) {
    fullpageRef.value.removeEventListener("scroll", scrollHandler);
  }
});

const skills = {
  languages: [
    { name: "TypeScript", level: 90 },
    { name: "JavaScript", level: 90 },
    { name: "HTML / CSS", level: 85 },
    { name: "SQL", level: 75 },
    { name: "Go", level: 70 },
    { name: "Python", level: 70 },
  ],
  backend: [
    { name: "NestJS", level: 90 },
    { name: "Node.js", level: 90 },
    { name: "Express", level: 85 },
  ],
  frontend: [
    { name: "Vue.js", level: 85 },
    { name: "Angular", level: 80 },
  ],
  databases: ["MongoDB", "Redis", "PostgreSQL", "MySQL", "SQL Server"],
  devops: [
    "Docker",
    "Kubernetes",
    "Helm",
    "GitHub Actions",
    "Jenkins",
    "SonarQube",
    "Azure ACR",
    "Trivy",
  ],
  tools: ["Git", "Sourcetree", "Postman", "Prometheus"],
  testing: ["Jest", "Supertest"],
  libraries: [
    "Mongoose",
    "Axios",
    "RxJS",
    "Zod",
    "JWT",
    "class-validator",
    "Day.js",
    "bcrypt",
  ],
  practices: [
    "REST API",
    "MQTT",
    "Microservices",
    "CI/CD",
    "Clean Architecture",
    "Modular Design",
  ],
};

const projects = [
  {
    title: "OTT Subscription Management",
    badge: "Production",
    description:
      "Microservices for managing subscription lifecycle of large-scale OTT streaming platforms — handling activation, suspension, termination, and recovery flows.",
    highlights: [
      "Handles high-volume subscription requests daily",
      "Modular NestJS architecture with versioned APIs (v1/v2)",
      "Field-level encryption for sensitive customer data",
      "Prometheus metrics & automated recovery mechanisms",
    ],
    techs: [
      "NestJS",
      "Node.js",
      "MongoDB",
      "Redis",
      "Docker",
      "Kubernetes",
    ],
    role: "Backend Developer",
    images: [] as string[],
  },
  {
    title: "SentraHub",
    badge: "Production",
    description:
      "Full-stack water monitoring platform for the Department of Water Resources. Displays real-time data from water tanks distributed to villages — collecting sensor data via Modbus, transmitting through MQTT, and visualizing with dashboards and summary reports.",
    highlights: [
      "Real-time monitoring of water tank levels across villages",
      "IoT data pipeline: Modbus sensors → MQTT → Backend → Dashboard",
      "Data visualization with charts and automated summary reports",
      "Built for the Department of Water Resources (กรมทรัพยากรน้ำ)",
    ],
    techs: ["Vue.js", "Node.js", "MQTT", "MySQL", "Modbus"],
    role: "Full-Stack Developer",
    images: ["/sentrahub/login.png", "/sentrahub/dashboard.png", "/sentrahub/project-detail.png"],
  },
];

const education = {
  degree: "Bachelor of Science",
  major: "Information Technology",
  university: "Thonburi University",
  universityTh: "มหาวิทยาลัยธนบุรี",
  period: "2018 - 2022",
};

const experiences = [
  {
    role: "Software Engineer",
    company: "Charoen Tut Co., Ltd. (CT Software)",
    period: "2023 - Present",
    description:
      "Building and maintaining OTT subscription management microservices for large-scale streaming platforms. Designing modular NestJS architectures with JWT auth, field-level encryption, Prometheus monitoring, and CI/CD pipelines deployed on Kubernetes.",
    techs: [
      "NestJS",
      "Node.js",
      "TypeScript",
      "MongoDB",
      "Redis",
      "Docker",
      "Kubernetes",
      "GitHub Actions",
      "Jest",
    ],
  },
  {
    role: "Intern / Junior Developer",
    company: "Charoen Tut Co., Ltd. (CT Software)",
    period: "2022 - 2023",
    description:
      "Started as an intern and transitioned to a full-time role. Gained hands-on experience in full-stack development, building web applications with Angular and Node.js.",
    techs: ["Angular", "Node.js", "TypeScript", "MongoDB", "Git"],
  },
];

// Intersection Observer for scroll animations
const observedElements = ref<Set<string>>(new Set());

function isVisible(id: string) {
  return observedElements.value.has(id);
}
</script>

<template>
  <main ref="fullpageRef" class="fullpage">
    <!-- Section Dots -->
    <nav class="section-dots">
      <button
        v-for="s in sections"
        :key="s.id"
        :class="['section-dot', { active: activeSection === s.id }]"
        @click="scrollToSection(s.id)"
        :aria-label="s.label"
      >
        <span class="section-dot-label">{{ s.label }}</span>
      </button>
    </nav>

    <!-- Hero Section -->
    <section id="hero" class="hero">
      <div class="hero-content">
        <p class="hero-greeting fade-in-up delay-1">Hi, my name is</p>
        <h1 class="hero-name fade-in-up delay-2">Sutee Mahawisetsin.</h1>
        <h2 class="hero-tagline fade-in-up delay-3">I build things for the web.</h2>
        <p class="hero-description fade-in-up delay-4">
          Full-Stack Software Engineer with <strong>4+ years</strong> of experience
          specializing in building scalable, high-performance web applications. Passionate
          about clean code, solid architecture, and delivering great user experiences.
        </p>
        <div class="hero-cta fade-in-up delay-5">
          <a
            href="#contact"
            class="btn btn-primary"
            @click.prevent="scrollToSection('contact')"
            >Get In Touch</a
          >
          <a
            href="#skills"
            class="btn btn-outline"
            @click.prevent="scrollToSection('skills')"
            >View My Skills</a
          >
        </div>
      </div>

      <div class="scroll-hint fade-in-up delay-5">
        <span>scroll</span>
      </div>
    </section>

    <!-- About Section -->
    <section
      id="about"
      data-animate="about"
      :class="{ 'animate-in': isVisible('about') }"
    >
      <h2 class="section-title" data-number="01.">About Me</h2>
      <div class="about-content">
        <div class="about-text">
          <p>
            Hello! I'm Sutee, a software engineer who enjoys building things that live on
            the internet. With over 4 years of professional experience, I've worked across
            the full stack — from crafting responsive frontends to designing robust
            backend architectures.
          </p>
          <p>
            I focus on writing clean, maintainable code and building well-structured
            projects. My experience spans multiple frameworks and languages, allowing me
            to choose the best tool for each challenge.
          </p>
          <p>Here are some technologies I've been working with:</p>
          <ul class="about-tech-list">
            <li>TypeScript / JavaScript</li>
            <li>NestJS / Node.js / Express</li>
            <li>Vue.js / Angular</li>
            <li>MongoDB / Redis / PostgreSQL</li>
            <li>Docker / Kubernetes / Helm</li>
            <li>GitHub Actions / Jenkins</li>
            <li>Jest / SonarQube</li>
            <li>Go / Python</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- Experience Section -->
    <section
      id="experience"
      class="tall-section"
      data-animate="experience"
      :class="{ 'animate-in': isVisible('experience') }"
    >
      <h2 class="section-title" data-number="02.">Experience</h2>
      <div class="timeline">
        <div v-for="(exp, index) in experiences" :key="index" class="timeline-item">
          <div class="timeline-dot"></div>
          <div class="timeline-content">
            <h3 class="timeline-role">{{ exp.role }}</h3>
            <p class="timeline-company">{{ exp.company }}</p>
            <span class="timeline-period">{{ exp.period }}</span>
            <p class="timeline-desc">{{ exp.description }}</p>
            <div class="timeline-techs">
              <span v-for="tech in exp.techs" :key="tech" class="tech-tag">{{
                tech
              }}</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Projects Section -->
    <section
      id="projects"
      class="tall-section"
      data-animate="projects"
      :class="{ 'animate-in': isVisible('projects') }"
    >
      <h2 class="section-title" data-number="03.">Projects</h2>
      <div class="projects-grid">
        <div v-for="(project, index) in projects" :key="index" class="project-card">
          <div class="project-header">
            <svg
              class="project-icon"
              viewBox="0 0 24 24"
              width="28"
              height="28"
              fill="none"
              stroke="currentColor"
              stroke-width="1.5"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <path
                d="M22 19a2 2 0 01-2 2H4a2 2 0 01-2-2V5a2 2 0 012-2h5l2 3h9a2 2 0 012 2z"
              />
            </svg>
            <span class="project-badge">{{ project.badge }}</span>
          </div>
          <div class="project-title-row">
            <h3 class="project-title">{{ project.title }}</h3>
            <button
              v-if="project.images.length"
              class="btn-preview"
              @click="openSlide(project.images)"
            >
              <svg
                viewBox="0 0 24 24"
                width="14"
                height="14"
                fill="none"
                stroke="currentColor"
                stroke-width="1.5"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z" />
                <circle cx="12" cy="12" r="3" />
              </svg>
              Preview
            </button>
          </div>
          <p class="project-role">{{ project.role }}</p>
          <p class="project-desc">{{ project.description }}</p>
          <ul class="project-highlights">
            <li v-for="(h, i) in project.highlights" :key="i">{{ h }}</li>
          </ul>
          <div class="project-techs">
            <span v-for="tech in project.techs" :key="tech" class="tech-tag">{{
              tech
            }}</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Skills Section -->
    <section
      id="skills"
      class="tall-section"
      data-animate="skills"
      :class="{ 'animate-in': isVisible('skills') }"
    >
      <h2 class="section-title" data-number="04.">Skills & Technologies</h2>

      <div class="skills-grid">
        <!-- Languages -->
        <div class="skill-card">
          <h3 class="skill-card-title">Languages</h3>
          <div class="skill-bars">
            <div
              v-for="skill in skills.languages"
              :key="skill.name"
              class="skill-bar-item"
            >
              <div class="skill-bar-header">
                <span>{{ skill.name }}</span>
                <span class="skill-percent">{{ skill.level }}%</span>
              </div>
              <div class="skill-bar-track">
                <div
                  class="skill-bar-fill"
                  :style="{ width: isVisible('skills') ? skill.level + '%' : '0%' }"
                ></div>
              </div>
            </div>
          </div>
        </div>

        <!-- Backend -->
        <div class="skill-card">
          <h3 class="skill-card-title">Backend</h3>
          <div class="skill-bars">
            <div v-for="skill in skills.backend" :key="skill.name" class="skill-bar-item">
              <div class="skill-bar-header">
                <span>{{ skill.name }}</span>
                <span class="skill-percent">{{ skill.level }}%</span>
              </div>
              <div class="skill-bar-track">
                <div
                  class="skill-bar-fill"
                  :style="{ width: isVisible('skills') ? skill.level + '%' : '0%' }"
                ></div>
              </div>
            </div>
          </div>
        </div>

        <!-- Frontend -->
        <div class="skill-card">
          <h3 class="skill-card-title">Frontend</h3>
          <div class="skill-bars">
            <div
              v-for="skill in skills.frontend"
              :key="skill.name"
              class="skill-bar-item"
            >
              <div class="skill-bar-header">
                <span>{{ skill.name }}</span>
                <span class="skill-percent">{{ skill.level }}%</span>
              </div>
              <div class="skill-bar-track">
                <div
                  class="skill-bar-fill"
                  :style="{ width: isVisible('skills') ? skill.level + '%' : '0%' }"
                ></div>
              </div>
            </div>
          </div>
        </div>

        <!-- Databases & Cache -->
        <div class="skill-card">
          <h3 class="skill-card-title">Databases & Cache</h3>
          <div class="skill-tags">
            <span v-for="db in skills.databases" :key="db" class="skill-tag">{{
              db
            }}</span>
          </div>
        </div>

        <!-- DevOps & CI/CD -->
        <div class="skill-card">
          <h3 class="skill-card-title">DevOps & CI/CD</h3>
          <div class="skill-tags">
            <span v-for="tool in skills.devops" :key="tool" class="skill-tag">{{
              tool
            }}</span>
          </div>
        </div>

        <!-- Tools -->
        <div class="skill-card">
          <h3 class="skill-card-title">Tools</h3>
          <div class="skill-tags">
            <span v-for="tool in skills.tools" :key="tool" class="skill-tag">{{
              tool
            }}</span>
          </div>
        </div>

        <!-- Testing -->
        <div class="skill-card">
          <h3 class="skill-card-title">Testing</h3>
          <div class="skill-tags">
            <span v-for="t in skills.testing" :key="t" class="skill-tag">{{ t }}</span>
          </div>
        </div>

        <!-- Libraries -->
        <div class="skill-card">
          <h3 class="skill-card-title">Libraries</h3>
          <div class="skill-tags">
            <span v-for="lib in skills.libraries" :key="lib" class="skill-tag">{{
              lib
            }}</span>
          </div>
        </div>

        <!-- Architecture & Practices -->
        <div class="skill-card">
          <h3 class="skill-card-title">Architecture & Practices</h3>
          <div class="skill-tags">
            <span v-for="p in skills.practices" :key="p" class="skill-tag">{{ p }}</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Education Section -->
    <section
      id="education"
      data-animate="education"
      :class="{ 'animate-in': isVisible('education') }"
    >
      <h2 class="section-title" data-number="05.">Education</h2>
      <div class="edu-card">
        <div class="edu-icon">
          <svg
            viewBox="0 0 24 24"
            width="32"
            height="32"
            fill="none"
            stroke="currentColor"
            stroke-width="1.5"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <path d="M22 10v6M2 10l10-5 10 5-10 5z" />
            <path d="M6 12v5c0 1.657 2.686 3 6 3s6-1.343 6-3v-5" />
          </svg>
        </div>
        <div class="edu-info">
          <h3 class="edu-degree">{{ education.degree }}</h3>
          <p class="edu-major">{{ education.major }}</p>
          <p class="edu-university">{{ education.university }}</p>
          <p class="edu-university-th">{{ education.universityTh }}</p>
          <span class="edu-period">{{ education.period }}</span>
        </div>
      </div>
    </section>

    <!-- Contact Section -->
    <section
      id="contact"
      data-animate="contact"
      :class="{ 'animate-in': isVisible('contact') }"
    >
      <h2 class="section-title" data-number="06.">Get In Touch</h2>
      <div class="contact-content">
        <p class="contact-text">
          I'm currently open to new opportunities and would love to hear from you. Whether
          you have a question, a project idea, or just want to say hi — my inbox is always
          open!
        </p>
        <div class="contact-links">
          <a href="mailto:sutee.mws@gmail.com" class="contact-link">
            <svg
              viewBox="0 0 24 24"
              width="20"
              height="20"
              fill="none"
              stroke="currentColor"
              stroke-width="1.5"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <rect x="2" y="4" width="20" height="16" rx="2" />
              <path d="M22 4L12 13 2 4" />
            </svg>
            <span>sutee.mws@gmail.com</span>
          </a>
          <a
            href="https://github.com/ishow16P"
            target="_blank"
            rel="noopener"
            class="contact-link"
          >
            <svg viewBox="0 0 24 24" width="20" height="20" fill="currentColor">
              <path
                d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"
              />
            </svg>
            <span>ishow16P</span>
          </a>
          <a
            href="https://www.linkedin.com/in/sutee-mahawisetsin-a42b27221/"
            target="_blank"
            rel="noopener"
            class="contact-link"
          >
            <svg viewBox="0 0 24 24" width="20" height="20" fill="currentColor">
              <path
                d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433a2.062 2.062 0 01-2.063-2.065 2.064 2.064 0 112.063 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"
              />
            </svg>
            <span>Sutee Mahawisetsin</span>
          </a>
        </div>
      </div>
      <footer class="footer">
        <p>Designed & Built by <span class="highlight">Sutee Mahawisetsin</span></p>
        <p class="footer-tech">Built with Vue.js + Three.js</p>
      </footer>
    </section>
    <!-- Image Slider Lightbox -->
    <Teleport to="body">
      <div v-if="slideImages.length" class="lightbox" @click="closeSlide">
        <button class="lightbox-close" @click="closeSlide">&times;</button>

        <button
          v-if="slideImages.length > 1"
          class="slide-btn slide-prev"
          @click.stop="prevSlide"
        >
          <svg
            viewBox="0 0 24 24"
            width="24"
            height="24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <polyline points="15 18 9 12 15 6" />
          </svg>
        </button>

        <div class="slide-content" @click.stop>
          <img :src="slideImages[slideIndex]" alt="Preview" :key="slideIndex" />
          <div v-if="slideImages.length > 1" class="slide-counter">
            {{ slideIndex + 1 }} / {{ slideImages.length }}
          </div>
          <div v-if="slideImages.length > 1" class="slide-dots">
            <button
              v-for="(_, i) in slideImages"
              :key="i"
              :class="['slide-dot', { active: slideIndex === i }]"
              @click="slideIndex = i"
            />
          </div>
        </div>

        <button
          v-if="slideImages.length > 1"
          class="slide-btn slide-next"
          @click.stop="nextSlide"
        >
          <svg
            viewBox="0 0 24 24"
            width="24"
            height="24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
            stroke-linecap="round"
            stroke-linejoin="round"
          >
            <polyline points="9 18 15 12 9 6" />
          </svg>
        </button>
      </div>
    </Teleport>
  </main>
</template>

<style scoped>
/* Hero */
.hero {
  justify-content: center;
  padding-top: 120px;
}

.hero-content {
  max-width: 700px;
}

.hero-greeting {
  font-family: var(--font-mono);
  font-size: 1rem;
  color: var(--color-primary);
  margin-bottom: 16px;
}

.hero-name {
  font-size: clamp(2.5rem, 7vw, 4rem);
  font-weight: 700;
  color: var(--color-heading);
  line-height: 1.1;
  margin-bottom: 8px;
  letter-spacing: -0.02em;
}

.hero-tagline {
  font-size: clamp(1.5rem, 4vw, 2.5rem);
  font-weight: 400;
  color: var(--color-secondary);
  line-height: 1.2;
  margin-bottom: 24px;
}

.hero-description {
  font-size: 1rem;
  color: var(--color-text);
  max-width: 500px;
  margin-bottom: 40px;
  line-height: 1.8;
  font-weight: 300;
}

.hero-description strong {
  color: var(--color-primary);
}

.hero-cta {
  display: flex;
  gap: 16px;
  flex-wrap: wrap;
}

/* Buttons */
.btn {
  display: inline-block;
  padding: 12px 28px;
  font-family: var(--font-mono);
  font-size: 0.85rem;
  border-radius: 8px;
  cursor: pointer;
  transition: var(--transition);
  text-decoration: none;
}

.btn-primary {
  background: rgba(100, 255, 218, 0.1);
  color: var(--color-primary);
  border: 1px solid rgba(100, 255, 218, 0.3);
}

.btn-primary:hover {
  background: rgba(100, 255, 218, 0.15);
  border-color: var(--color-primary);
  color: var(--color-primary);
}

.btn-outline {
  background: transparent;
  color: var(--color-text);
  border: 1px solid rgba(255, 255, 255, 0.15);
}

.btn-outline:hover {
  border-color: rgba(255, 255, 255, 0.4);
  color: var(--color-heading);
}

.btn-lg {
  padding: 14px 40px;
  font-size: 0.9rem;
}

/* Scroll Hint */
.scroll-hint {
  margin-top: auto;
  text-align: center;
  padding-bottom: 24px;
}

.scroll-hint span {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  color: var(--color-secondary);
  letter-spacing: 0.2em;
  text-transform: uppercase;
  opacity: 0.4;
}

/* About */
.about-content {
  max-width: 700px;
}

.about-text p {
  color: var(--color-text);
  margin-bottom: 16px;
  font-size: 1rem;
  line-height: 1.8;
  font-weight: 300;
}

.about-tech-list {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 8px 16px;
  list-style: none;
  margin-top: 20px;
}

.about-tech-list li {
  font-family: var(--font-mono);
  font-size: 0.85rem;
  color: var(--color-text);
}

.about-tech-list li::before {
  content: "▹ ";
  color: var(--color-primary);
}

/* Skills */
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 24px;
}

.skill-card {
  background: var(--color-bg-card);
  backdrop-filter: blur(12px);
  border: 1px solid var(--color-border);
  border-radius: 12px;
  padding: 28px;
  transition: var(--transition);
}

.skill-card:hover {
  border-color: rgba(100, 255, 218, 0.25);
  transform: translateY(-2px);
}

.skill-card-title {
  font-family: var(--font-mono);
  font-size: 0.85rem;
  color: var(--color-primary);
  margin-bottom: 20px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  font-weight: 500;
}

.skill-bar-item {
  margin-bottom: 14px;
}

.skill-bar-header {
  display: flex;
  justify-content: space-between;
  font-size: 0.85rem;
  margin-bottom: 6px;
}

.skill-percent {
  font-family: var(--font-mono);
  color: var(--color-primary);
  font-size: 0.8rem;
}

.skill-bar-track {
  height: 4px;
  background: rgba(255, 255, 255, 0.06);
  border-radius: 2px;
  overflow: hidden;
}

.skill-bar-fill {
  height: 100%;
  background: var(--color-primary);
  border-radius: 2px;
  opacity: 0.7;
  transition: width 1.2s cubic-bezier(0.4, 0, 0.2, 1);
}

.skill-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.skill-tag {
  font-family: var(--font-mono);
  font-size: 0.8rem;
  padding: 6px 14px;
  background: rgba(255, 255, 255, 0.05);
  color: var(--color-text);
  border-radius: 6px;
  border: 1px solid rgba(255, 255, 255, 0.08);
}

/* Projects */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
  gap: 24px;
}

.project-card {
  background: var(--color-bg-card);
  backdrop-filter: blur(12px);
  border: 1px solid var(--color-border);
  border-radius: 12px;
  padding: 28px;
  transition: var(--transition);
  display: flex;
  flex-direction: column;
}

.project-card:hover {
  border-color: rgba(100, 255, 218, 0.25);
  transform: translateY(-2px);
}

.project-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

.project-icon {
  color: var(--color-primary);
}

.project-badge {
  font-family: var(--font-mono);
  font-size: 0.7rem;
  padding: 4px 10px;
  border-radius: 20px;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  background: rgba(100, 255, 218, 0.08);
  color: var(--color-primary);
  border: 1px solid rgba(100, 255, 218, 0.2);
}

.project-title-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 4px;
}

.project-title {
  font-size: 1.15rem;
  color: var(--color-heading);
  font-weight: 600;
}

.project-role {
  font-family: var(--font-mono);
  font-size: 0.8rem;
  color: var(--color-primary);
  margin-bottom: 12px;
}

.project-desc {
  font-size: 0.9rem;
  color: var(--color-text);
  line-height: 1.7;
  font-weight: 300;
  margin-bottom: 16px;
}

.project-highlights {
  list-style: none;
  margin-bottom: 20px;
  flex: 1;
}

.project-highlights li {
  font-size: 0.85rem;
  color: var(--color-secondary);
  line-height: 1.6;
  padding-left: 16px;
  position: relative;
  margin-bottom: 4px;
}

.project-highlights li::before {
  content: "~";
  position: absolute;
  left: 0;
  color: var(--color-primary);
  font-family: var(--font-mono);
}

.project-techs {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
  margin-top: auto;
}

.btn-preview {
  display: flex;
  align-items: center;
  gap: 6px;
  background: none;
  border: 1px solid rgba(100, 255, 218, 0.25);
  color: var(--color-primary);
  font-family: var(--font-mono);
  font-size: 0.75rem;
  padding: 6px 14px;
  border-radius: 6px;
  cursor: pointer;
  white-space: nowrap;
  transition: var(--transition);
}

.btn-preview:hover {
  background: rgba(100, 255, 218, 0.1);
  border-color: var(--color-primary);
}

/* Lightbox Slider */
.lightbox {
  position: fixed;
  inset: 0;
  z-index: 200;
  background: rgba(0, 0, 0, 0.92);
  backdrop-filter: blur(12px);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  padding: 40px;
  cursor: pointer;
}

.lightbox-close {
  position: absolute;
  top: 16px;
  right: 24px;
  background: none;
  border: none;
  color: var(--color-secondary);
  font-size: 2rem;
  cursor: pointer;
  transition: color 0.2s;
  line-height: 1;
  z-index: 1;
}

.lightbox-close:hover {
  color: var(--color-primary);
}

.slide-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 16px;
  max-width: 85vw;
  cursor: default;
}

.slide-content img {
  max-width: 85vw;
  max-height: 75vh;
  object-fit: contain;
  border-radius: 8px;
  box-shadow: 0 0 60px rgba(0, 0, 0, 0.5);
  animation: slideFade 0.3s ease;
}

@keyframes slideFade {
  from {
    opacity: 0;
    transform: scale(0.97);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.slide-btn {
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid rgba(255, 255, 255, 0.12);
  color: var(--color-text);
  width: 44px;
  height: 44px;
  border-radius: 50%;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: var(--transition);
  flex-shrink: 0;
}

.slide-btn:hover {
  background: rgba(100, 255, 218, 0.15);
  border-color: var(--color-primary);
  color: var(--color-primary);
}

.slide-counter {
  font-family: var(--font-mono);
  font-size: 0.8rem;
  color: var(--color-secondary);
}

.slide-dots {
  display: flex;
  gap: 8px;
}

.slide-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.2);
  border: none;
  padding: 0;
  cursor: pointer;
  transition: var(--transition);
}

.slide-dot.active {
  background: var(--color-primary);
}

@media (max-width: 768px) {
  .lightbox {
    padding: 20px 8px;
  }
  .slide-btn {
    width: 36px;
    height: 36px;
  }
  .slide-content img {
    max-width: 90vw;
    max-height: 65vh;
  }
}

/* Education */
.edu-card {
  background: var(--color-bg-card);
  backdrop-filter: blur(12px);
  border: 1px solid var(--color-border);
  border-radius: 12px;
  padding: 32px;
  display: flex;
  align-items: flex-start;
  gap: 24px;
  max-width: 500px;
}

.edu-icon {
  color: var(--color-primary);
  flex-shrink: 0;
  margin-top: 2px;
}

.edu-degree {
  font-size: 1.15rem;
  color: var(--color-heading);
  font-weight: 600;
  margin-bottom: 4px;
}

.edu-major {
  font-size: 0.95rem;
  color: var(--color-text);
  margin-bottom: 8px;
}

.edu-university {
  font-size: 0.9rem;
  color: var(--color-secondary);
}

.edu-university-th {
  font-size: 0.85rem;
  color: var(--color-secondary);
  opacity: 0.7;
  margin-bottom: 8px;
}

.edu-period {
  font-family: var(--font-mono);
  font-size: 0.8rem;
  color: var(--color-primary);
}

/* Timeline */
.timeline {
  position: relative;
  padding-left: 32px;
}

.timeline::before {
  content: "";
  position: absolute;
  left: 7px;
  top: 0;
  bottom: 0;
  width: 2px;
  background: var(--color-border);
}

.timeline-item {
  position: relative;
  margin-bottom: 40px;
}

.timeline-dot {
  position: absolute;
  left: -32px;
  top: 6px;
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: var(--color-bg);
  border: 2px solid var(--color-primary);
}

.timeline-content {
  background: var(--color-bg-card);
  backdrop-filter: blur(12px);
  border: 1px solid var(--color-border);
  border-radius: 12px;
  padding: 24px;
}

.timeline-role {
  font-size: 1.1rem;
  color: var(--color-heading);
  margin-bottom: 2px;
}

.timeline-company {
  font-size: 0.9rem;
  color: var(--color-secondary);
  margin-bottom: 4px;
}

.timeline-period {
  font-family: var(--font-mono);
  font-size: 0.85rem;
  color: var(--color-primary);
}

.timeline-desc {
  color: var(--color-text);
  margin-top: 12px;
  line-height: 1.7;
  font-weight: 300;
}

.timeline-techs {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 16px;
}

.tech-tag {
  font-family: var(--font-mono);
  font-size: 0.75rem;
  padding: 4px 10px;
  background: rgba(255, 255, 255, 0.05);
  color: var(--color-secondary);
  border-radius: 4px;
}

/* Contact */
.contact-content {
  text-align: center;
  max-width: 600px;
  margin: 0 auto;
}

.contact-text {
  color: var(--color-text);
  font-size: 1rem;
  line-height: 1.8;
  margin-bottom: 40px;
  font-weight: 300;
}

.contact-links {
  display: inline-flex;
  flex-direction: column;
  gap: 16px;
  text-align: left;
}

.contact-link {
  display: grid;
  grid-template-columns: 20px 1fr;
  align-items: center;
  gap: 12px;
  color: var(--color-secondary);
  font-family: var(--font-mono);
  font-size: 0.9rem;
  transition: var(--transition);
}

.contact-link:hover {
  color: var(--color-primary);
}

.contact-link svg {
  flex-shrink: 0;
}

/* Footer */
.footer {
  text-align: center;
  padding: 24px 0 0;
  margin-top: auto;
  font-family: var(--font-mono);
  font-size: 0.8rem;
  color: var(--color-secondary);
}

.highlight {
  color: var(--color-primary);
}

.footer-tech {
  margin-top: 8px;
  font-size: 0.7rem;
  opacity: 0.6;
}

/* Section Animation */
section[data-animate] {
  opacity: 0;
  transform: translateY(40px);
  transition: opacity 0.8s ease, transform 0.8s ease;
}

section.animate-in {
  opacity: 1;
  transform: translateY(0);
}

/* Responsive */
@media (max-width: 768px) {
  .hero {
    padding-top: 80px;
  }

  .hero-name {
    font-size: clamp(2rem, 8vw, 2.8rem);
  }

  .hero-tagline {
    font-size: clamp(1.2rem, 5vw, 1.8rem);
  }

  .hero-description {
    font-size: 0.9rem;
    margin-bottom: 28px;
  }

  .hero-cta {
    flex-direction: column;
    align-items: flex-start;
  }

  .hero-cta .btn {
    width: 100%;
    text-align: center;
  }

  .about-content {
    max-width: 100%;
  }

  .about-tech-list {
    grid-template-columns: 1fr;
  }

  .skills-grid {
    grid-template-columns: 1fr;
  }

  .skill-card {
    padding: 20px;
  }

  .projects-grid {
    grid-template-columns: 1fr;
  }

  .project-card {
    padding: 20px;
  }

  .project-title-row {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }

  .project-title {
    font-size: 1.05rem;
  }

  .project-desc {
    font-size: 0.85rem;
  }

  .project-highlights li {
    font-size: 0.8rem;
  }

  .timeline {
    padding-left: 24px;
  }

  .timeline-dot {
    left: -24px;
    width: 12px;
    height: 12px;
  }

  .timeline::before {
    left: 5px;
  }

  .timeline-content {
    padding: 18px;
  }

  .timeline-role {
    font-size: 1rem;
  }

  .timeline-desc {
    font-size: 0.85rem;
  }

  .edu-card {
    flex-direction: column;
    gap: 16px;
    max-width: 100%;
    padding: 24px;
  }

  .contact-content {
    text-align: left;
  }

  .contact-links {
    width: 100%;
  }

  .contact-link {
    font-size: 0.8rem;
  }

  .footer {
    font-size: 0.7rem;
  }

  .footer-tech {
    font-size: 0.65rem;
  }
}

@media (max-width: 480px) {
  .hero {
    padding-top: 70px;
  }

  .hero-greeting {
    font-size: 0.85rem;
  }

  .skill-tag {
    font-size: 0.7rem;
    padding: 4px 10px;
  }

  .tech-tag {
    font-size: 0.65rem;
    padding: 3px 8px;
  }

  .btn-preview {
    font-size: 0.7rem;
    padding: 4px 10px;
  }
}
</style>
