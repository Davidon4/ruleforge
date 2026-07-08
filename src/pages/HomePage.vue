<script setup lang="ts">
import { ref } from 'vue'

const ruleDescription = ref('')
const generatedRules = ref<string[]>([])

const generateRules = () => {
  if (ruleDescription.value.trim()) {
    // This is a placeholder - in real app you'd call an API
    generatedRules.value = [
      `Improved rule based on: ${ruleDescription.value}`,
      'Alternative suggestion: Be more specific with conditions',
      'Consider adding exceptions and edge cases'
    ]
  }
}
</script>

<template>
  <section class="home-page">
    <div class="content-card">
      <!-- <p class="eyebrow">Welcome</p> -->
      <h1 class="title">RuleForge</h1>
      <!-- <p class="description">
        This is your first Vue page. The app is now using a dedicated page component and router.
      </p> -->
      <input 
        class="form-input" 
        type="text" 
        placeholder="Describe your rule" 
        v-model="ruleDescription"
        @keyup.enter="generateRules"
      />

      <div v-if="generatedRules.length === 0" class="template-section">
        <h3>Generate better rules</h3>
        <p>Describe your rule and we'll generate a better one for you</p>
      </div>

      <div v-if="generatedRules.length > 0" class="rules-card">
        <h3 class="rules-title">Generated Rules</h3>
        <div class="rules-list">
          <div v-for="(rule, index) in generatedRules" :key="index" class="rule-item">
            {{ rule }}
          </div>
        </div>
      </div>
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

.content-card {
  max-width: 800px;
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.title{
  font-size: 2.5rem;
  font-weight: 700;
  color: #0f172a;
}

.form-input {
  width: 100%;
  max-width: 600px;
  height: 3.0rem;
  padding: 0.75rem 1rem;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 1rem;
  margin-bottom: 1.5rem;
}

.template-section {
  text-align: center;
  margin-top: 1rem;
}

.template-section h3 {
  font-size: 1.25rem;
  color: #0f172a;
  margin-bottom: 0.5rem;
}

.template-section p {
  color: #64748b;
  font-size: 0.95rem;
}

.rules-card {
  width: 100%;
  max-width: 600px;
  margin-top: 1.5rem;
  padding: 1.5rem;
  border-radius: 12px;
  background: white;
  box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06);
}

.rules-title {
  font-size: 1.25rem;
  color: #0f172a;
  margin: 0 0 1rem;
  font-weight: 600;
}

.rules-list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.rule-item {
  padding: 1rem;
  border-radius: 8px;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  font-size: 0.95rem;
  color: #334155;
  line-height: 1.5;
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
