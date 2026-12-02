<script setup lang="ts">
import { computed } from 'vue'
import BrandSequence from '../theme/components/BrandSequence.vue'

const props = defineProps<{
  file: string
  steps: { from: number; to: number; title: string }[]
}>()

// The architecture document is the single source of truth, including alternatives.
const documents = import.meta.glob<string>('../diagrams/*.md', {
  eager: true, query: '?raw', import: 'default',
})
const source = computed(() => {
  const path = '../diagrams/' + props.file + '.md'
  const document = documents[path]
  const match = document?.match(/^```mermaid\s*\r?\n(sequenceDiagram[\s\S]*?)^\s*```/m)
  if (!match) throw new Error('Sequence diagram not found: ' + path)
  return match[1]
})
</script>

<template>
  <BrandSequence
    :source="source"
    :steps="steps"
    :intro="true"
    collapse-inactive
    :outro="false"
    :show-controls="true"
    :show-step-number="false"
  />
</template>
