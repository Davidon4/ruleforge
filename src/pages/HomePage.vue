<script setup lang="ts"></script>

<template>
  <section class="home-page">
    <div class="content-card">
      <!-- <p class="eyebrow">Welcome</p> -->
      <h1>RuleForge</h1>
      <!-- <p class="description">
        This is your first Vue page. The app is now using a dedicated page component and router.
      </p> -->
      <input class="form-input" type="text" placeholder="Describe your rule" />
      <!-- <router-li/nk to="/" class="primary-link">Start exploring</router-link> -->
    </div>
  </section>
</template>

<style scoped>
.home-page {
  min-height: 100vh;
  display: grid;
  justify-items: center;
  /* place-items: center; */
  padding: 2rem;
  background: linear-gradient(135deg, #f8fafc 0%, #e2e8f0 100%);
}

/* .content-card {
  max-width: 700px;
  width: 100%;
  padding: 2rem;
  border-radius: 16px;
  background: white;
  box-shadow: 0 20px 45px rgba(15, 23, 42, 0.12);
} */

.form-input {
  width: 100%;
  height: 3.0rem;
  padding: 0.75rem 1rem;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 1rem;
}

.eyebrow {
  margin: 0 0 0.5rem;
  font-size: 0.85rem;
  font-weight: 700;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: #4f46e5;
}

h1 {
  margin: 0 0 0.75rem;
  font-size: 2rem;
  color: #0f172a;
}

.description {
  margin: 0 0 1.25rem;
  line-height: 1.6;
  color: #475569;
}

.primary-link {
  display: inline-block;
  padding: 0.75rem 1rem;
  border-radius: 999px;
  background: #4f46e5;
  color: white;
  text-decoration: none;
  font-weight: 600;
}
</style>
