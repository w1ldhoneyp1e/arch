<script setup lang="ts">
import { computed } from 'vue'
const props = defineProps<{ sponsored: number; personal: number }>()
const total = computed(() => props.sponsored + props.personal)
const format = (value: number) => new Intl.NumberFormat('ru-RU').format(value) + ' ₽'
</script>
<template>
  <figure class="reward-split">
    <figcaption>Вознаграждение за находку</figcaption>
    <div class="reward-total">{{ format(total) }}</div>
    <div class="reward-bar" role="img" :aria-label="`Рекламная часть ${format(sponsored)}, личная часть ${format(personal)}`">
      <span class="reward-sponsored" :style="{ flexGrow: sponsored }" />
      <span class="reward-personal" :style="{ flexGrow: personal }" />
    </div>
    <div class="reward-legend"><span><i class="reward-sponsored" /> Рекламная акция</span><strong>{{ format(sponsored) }}</strong><span><i class="reward-personal" /> Средства владельца</span><strong>{{ format(personal) }}</strong></div>
  </figure>
</template>

<style scoped>
.reward-total { font-family: var(--brand-heading); font-weight: 500; letter-spacing: -.045em; line-height: 1.08; }
.reward-split { margin: 0; padding: 8px 0; width: min(580px, 100%); }
.reward-split figcaption { font-size: 17px; margin-bottom: 10px; }
.reward-total { font-size: 76px; margin-bottom: 24px; }
.reward-bar { display: flex; height: 16px; gap: 3px; }
.reward-bar > span { flex-basis: 0; }
.reward-sponsored { background: var(--brand-orange); }
.reward-personal { background: var(--brand-graphite); }
.reward-legend { display: grid; grid-template-columns: 1fr auto; gap: 12px; margin-top: 22px; font-size: 17px; align-items: center; }
.reward-legend i { display: inline-block; width: 10px; height: 10px; margin-right: 5px; }
</style>
