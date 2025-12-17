<!-- Nuxt 3 Portfolio (Static, Netlify/Vercel Ready)
This is a recruiter-focused portfolio for a Laravel / PHP / Vue / Nuxt / Docker developer
Deploy: `nuxi generate` → dist/
-->

<script setup lang="ts">

  const {
    public: { email, github, linkedin }
  } = useRuntimeConfig()

const projects = [
  {
    title: 'ipNX Sales Portal',
    stack: ['Vue.js', 'Bootstrap', 'REST APIs'],
    description: 'Enterprise sales portal frontend for onboarding, plan purchase, KYC document uploads, and installation scheduling. Built as part of a cross-functional team at ipNX Nigeria.',
    role: 'Frontend Developer (Vue.js)',
    note: 'Backend services were implemented by another team.',
    link: 'https://salesportal.ipnxnigeria.net/'
  },
  {
    title: 'Expense Tracker SaaS',
    stack: ['Nuxt 3', 'Tailwind', 'Pinia'],
    description: 'A responsive expense management application with authentication, category-based tracking, and basic analytics. Designed with a clean UI and scalable state management.',
    link: 'https://expense-traquer.netlify.app/'
  },
  {
    title: 'TODO App',
    stack: ['Nuxt 3', 'Tailwind', 'Pinia'],
    description: 'A lightweight task management application demonstrating state management, component-based architecture, and clean UI patterns in Nuxt.',
    link: 'https://to-do-livid-phi.vercel.app/'
  },
  {
    title: 'Flip coin',
    stack: ['Nuxt 3', 'Tailwind', 'Pinia'],
    description:  'A simple marketing landing page focused on layout, responsiveness, and modern UI styling using Tailwind CSS.',
    link: 'https://flip-coin-mauve.vercel.app/'
  },
  {
    title: 'HizoxNYSC',
    stack: ['Nuxt 3', 'Tailwind', 'Pinia'],
    description: 'A web portal built to support NYSC-related processes, featuring structured forms, state management, and a responsive user interface optimized for clarity and usability.',
    link: 'https://nysc.hizo.africa/'
  }
]
</script>

<template>
  <div class="min-h-screen bg-[#0B0F19] text-white font-sans">
    <!-- Hero -->
    <section class="max-w-6xl mx-auto px-6 py-24">
      <h1 class="text-4xl md:text-6xl font-bold leading-tight">
        Software Developer
        <span class="block text-indigo-400">Laravel • PHP • Vue • Nuxt • Docker</span>
      </h1>
      <p class="mt-6 max-w-2xl text-gray-300">
        I build scalable backend systems, clean APIs and modern frontend applications.
        Focused on performance, maintainability and real‑world business needs.
      </p>
      <div class="mt-8 flex gap-4">
        <a href="#projects" class="px-6 py-3 bg-indigo-500 rounded-xl font-medium hover:bg-indigo-600">View Projects</a>
        <a href="#contact" class="px-6 py-3 border border-gray-600 rounded-xl hover:border-gray-400">Contact Me</a>
      </div>
    </section>

    <!-- Skills -->
    <section class="bg-[#11162A]">
      <div class="max-w-6xl mx-auto px-6 py-20">
        <h2 class="text-3xl font-semibold mb-10">Core Skills</h2>
        <div class="grid md:grid-cols-3 gap-6">
          <div class="p-6 bg-[#0B0F19] rounded-2xl shadow">
            <h3 class="font-semibold text-lg mb-2">Backend</h3>
            <p class="text-gray-400">Laravel, PHP, REST APIs, Authentication, MySQL, MVC Architecture</p>
          </div>
          <div class="p-6 bg-[#0B0F19] rounded-2xl shadow">
            <h3 class="font-semibold text-lg mb-2">Frontend</h3>
            <p class="text-gray-400">Vue 3, Nuxt 3, Pinia, Tailwind CSS, Forms & Dashboards</p>
          </div>
          <div class="p-6 bg-[#0B0F19] rounded-2xl shadow">
            <h3 class="font-semibold text-lg mb-2">DevOps</h3>
            <p class="text-gray-400">Docker, CI/CD Basics, Environment Configuration, Deployment</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Projects -->
    <section id="projects">
      <div class="max-w-6xl mx-auto px-6 py-20">
        <h2 class="text-3xl font-semibold mb-10">Projects</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="p in projects" :key="p.title" class="p-6 bg-[#11162A] rounded-2xl">
            <h3 class="text-xl font-semibold mb-2">{{ p.title }}</h3>
            <p class="text-gray-400 mb-4">{{ p.description }}</p>
            <div class="flex flex-wrap gap-2 mb-4">
              <span v-for="s in p.stack" :key="s" class="text-xs px-3 py-1 bg-indigo-500/10 text-indigo-300 rounded-full">
                {{ s }}
              </span>
            </div>
            <a :href="p.link" target="_blank" class="text-indigo-400 hover:underline">View Details →</a>
          </div>
        </div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="bg-[#11162A]">
      <div class="max-w-6xl mx-auto px-6 py-20">
        <h2 class="text-3xl font-semibold mb-6">Let’s Work Together</h2>
        <p class="text-gray-400 mb-8 max-w-xl">
          I'm open to full‑time roles, contract work and remote opportunities.
          If you're looking for a developer who understands both backend and frontend,
          let's talk.
        </p>
        <div class="flex gap-4">
          <a :href="`mailto:${email}`" class="px-6 py-3 bg-indigo-500 rounded-xl hover:bg-indigo-600">Email Me</a>
          <a :href="github" target="_blank" class="px-6 py-3 border border-gray-600 rounded-xl hover:border-gray-400">GitHub</a>
          <a :href="linkedin" target="_blank" class="px-6 py-3 border border-gray-600 rounded-xl hover:border-gray-400">LinkedIn</a>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="text-center py-8 text-gray-500 text-sm">
      © {{ new Date().getFullYear() }} Software Developer Portfolio
    </footer>
  </div>
</template>

<style scoped>
body { margin: 0 }
</style>
