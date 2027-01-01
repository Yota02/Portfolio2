<script setup lang="ts">
import { useI18n } from 'vue-i18n'
import { techIconMap, type PipelineStep } from '@/data/projects'
import { FileText, Dna, ArrowRight, Workflow } from 'lucide-vue-next'
import type { Component } from 'vue'

const { t } = useI18n()

defineProps<{ steps: PipelineStep[] }>()

const baseUrl = import.meta.env.BASE_URL

const lucideIcons: Record<string, Component> = { FileText, Dna }

const logoSrc = (logo: string) => {
  const file = techIconMap[logo]
  return file ? `${baseUrl}icone/${file}${file.includes('.') ? '' : '.webp'}` : ''
}
</script>

<template>
  <section class="bio-pipeline reveal-up">
    <div class="pipeline-header">
      <Workflow :size="24" class="pipeline-icon" />
      <h2>{{ t('projects.pipeline.title') }}</h2>
    </div>
    <p class="pipeline-subtitle">{{ t('projects.pipeline.subtitle') }}</p>

    <div class="steps">
      <template v-for="(step, i) in steps" :key="i">
        <div class="step">
          <div class="step-icon">
            <img v-if="step.logo && logoSrc(step.logo)" :src="logoSrc(step.logo)" :alt="step.logo" loading="lazy" />
            <component
              v-else-if="step.lucide && lucideIcons[step.lucide]"
              :is="lucideIcons[step.lucide]"
              :size="30"
            />
          </div>
          <h3>{{ t(step.title) }}</h3>
          <p>{{ t(step.description) }}</p>
        </div>
        <ArrowRight v-if="i < steps.length - 1" class="step-arrow" :size="22" />
      </template>
    </div>
  </section>
</template>

<style scoped>
.bio-pipeline {
  background: var(--color-background-soft);
  border: 1px solid var(--color-border);
  border-radius: 20px;
  padding: 2rem;
  margin-bottom: 2rem;
}

.pipeline-header {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  margin-bottom: 0.5rem;
}

.pipeline-header h2 {
  font-size: 1.5rem;
  font-weight: 800;
  margin: 0;
  color: var(--color-heading);
}

.pipeline-icon {
  color: var(--primary);
}

.pipeline-subtitle {
  margin: 0 0 1.75rem;
  color: var(--color-text);
  opacity: 0.75;
  line-height: 1.6;
}

.steps {
  display: flex;
  align-items: stretch;
  gap: 0.5rem;
}

.step {
  flex: 1 1 0;
  min-width: 130px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  text-align: center;
  padding: 1.25rem 0.75rem;
  background: var(--color-background);
  border: 1px solid var(--color-border);
  border-radius: 16px;
}

.step-icon {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background: var(--color-background-soft);
  border: 1px solid var(--color-border);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--primary);
  flex: none;
}

.step-icon img {
  width: 44px;
  height: 44px;
  object-fit: contain;
}

.step h3 {
  font-size: 0.95rem;
  font-weight: 700;
  margin: 0;
  color: var(--color-heading);
}

.step p {
  font-size: 0.8rem;
  line-height: 1.5;
  margin: 0;
  color: var(--color-text);
  opacity: 0.75;
}

.step-arrow {
  align-self: center;
  flex: none;
  color: var(--primary);
  opacity: 0.6;
}

@media (max-width: 900px) {
  .steps {
    flex-wrap: wrap;
  }

  .step {
    flex: 1 1 40%;
  }

  .step-arrow {
    display: none;
  }
}
</style>
