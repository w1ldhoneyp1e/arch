<script setup lang="ts">
defineProps<{ kind: 'ai' | 'logical' | 'deployment' }>()
const groups = [
  { title: 'Поиск', names: ['Pet Search', 'Search Activity', 'Geo Search'] },
  { title: 'Идентификация', names: ['AI Matching', 'Media'] },
  { title: 'Финансирование', names: ['Advertising', 'Funding Campaigns', 'Rewards'] },
  { title: 'Поддержка', names: ['Identity', 'Moderation', 'Messaging', 'Notifications'] },
]
const aiNodes = [
  { x: 30, y: 65, title: 'Pet Search', desc: 'Профили питомцев' },
  { x: 310, y: 65, title: 'Media', desc: 'Фото для индексации' },
  { x: 30, y: 225, title: 'Geo Search', desc: 'Географические признаки' },
  { x: 310, y: 225, title: 'Notifications', desc: 'Уведомление и email' },
]
</script>

<template>
  <svg v-if="kind === 'ai'" class="brand-architecture-diagram" viewBox="0 0 880 330" role="img" aria-label="Логическое представление AI Matching">
    <defs><marker id="ai-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0 0L10 5L0 10Z" class="arrow-fill"/></marker></defs>
    <rect class="boundary" x="12" y="10" width="548" height="306" />
    <text class="heading" x="30" y="37">Business Application</text>
    <g v-for="node in aiNodes" :key="node.title">
      <rect class="node" :x="node.x" :y="node.y" width="226" height="58" />
      <text class="name" :x="node.x+113" :y="node.y+24">{{ node.title }}</text>
      <text class="detail" :x="node.x+113" :y="node.y+43">{{ node.desc }}</text>
    </g>
    <path class="connection" d="M208 145 V134 H143 V123" marker-end="url(#ai-arrow)" />
    <path class="connection" d="M364 145 V134 H423 V123" marker-end="url(#ai-arrow)" />
    <path class="connection" d="M208 205 V215 H143 V225" marker-end="url(#ai-arrow)" />
    <path class="connection" d="M364 205 V215 H423 V225" marker-end="url(#ai-arrow)" />
    <rect class="emphasis" x="174" y="145" width="224" height="60" />
    <text class="name" x="286" y="170">AI Matching</text>
    <text class="detail" x="286" y="189">Идентификация</text>
    <path class="connection" d="M398 160 H584 V97 H622" marker-end="url(#ai-arrow)" />
    <path class="connection" d="M398 190 H584 V251 H622" marker-end="url(#ai-arrow)" />
    <rect class="node" x="622" y="59" width="244" height="76" />
    <text class="name" x="744" y="88">ML Inference</text>
    <text class="detail" x="744" y="111">Генерация эмбеддингов</text>
    <rect class="node" x="622" y="213" width="244" height="76" />
    <text class="name" x="744" y="243">Vector Storage</text>
    <text class="detail" x="744" y="266">Индекс всех питомцев</text>
  </svg>
  <svg v-else-if="kind === 'logical'" class="brand-architecture-diagram" viewBox="0 0 880 350" role="img" aria-label="Общее логическое представление системы">
    <defs><marker id="logical-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0L10 5L0 10Z" class="arrow-fill"/></marker></defs>
    <rect class="node" x="304" y="3" width="272" height="32" />
    <text class="name" x="440" y="24">Мобильный / веб-клиент</text>
    <path class="connection" d="M440 35 V49" marker-end="url(#logical-arrow)" />
    <rect class="boundary" x="10" y="50" width="860" height="201" />
    <text class="heading" x="24" y="74">Business Application</text>
    <g v-for="(group, i) in groups" :key="group.title" :transform="`translate(${24+i*210},88)`">
      <text class="group-title" x="0" y="17">{{ group.title }}</text>
      <g v-for="(name,j) in group.names" :key="name" :transform="`translate(0,${28+j*32})`">
        <rect :class="['AI Matching','Funding Campaigns','Rewards'].includes(name) ? 'emphasis' : 'node'" width="202" height="27" />
        <text class="module-name" x="101" y="18">{{ name }}</text>
      </g>
    </g>
    <path class="connection" d="M440 251 V270" marker-end="url(#logical-arrow)" />
    <g v-for="(label,i) in ['ML Inference','Vector Storage','Object Storage','Business DB','Payment / Email']" :key="label" :transform="`translate(${10+i*174},276)`">
      <rect class="node" width="164" height="55" />
      <text class="module-name" x="82" y="32">{{ label }}</text>
    </g>
  </svg>
  <svg v-else class="brand-architecture-diagram" viewBox="0 0 880 330" role="img" aria-label="Развёртывание приложения и сервера инференса">
    <defs><marker id="deploy-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto"><path d="M0 0L10 5L0 10Z" class="arrow-fill"/></marker></defs>
    <rect class="node" x="30" y="5" width="288" height="36" />
    <text class="name" x="174" y="28">Мобильный / веб-клиент</text>
    <path class="connection" d="M174 41 V75" marker-end="url(#deploy-arrow)" />
    <text class="detail left" x="185" y="62">HTTPS</text>
    <rect class="boundary" x="30" y="77" width="352" height="132" />
    <text class="heading" x="47" y="101">Application Server</text>
    <rect class="node" x="47" y="114" width="318" height="58" />
    <text class="name" x="206" y="138">Business Application</text>
    <text class="detail" x="206" y="156">Все бизнес-модули</text>
    <text class="detail" x="206" y="194">Собственные CPU / RAM</text>
    <rect class="boundary" x="506" y="77" width="344" height="132" />
    <text class="heading" x="523" y="101">Inference Server</text>
    <rect class="emphasis" x="523" y="114" width="310" height="58" />
    <text class="name" x="678" y="138">ML Inference</text>
    <text class="detail" x="678" y="156">Предобученная модель</text>
    <text class="detail" x="678" y="194">Отдельные мощности CPU / GPU</text>
    <path class="connection" d="M382 143 H506" marker-end="url(#deploy-arrow)" />
    <text class="detail" x="444" y="131">HTTP API</text>
    <path class="connection" d="M174 209 V245" marker-end="url(#deploy-arrow)" />
    <rect class="node" x="30" y="247" width="370" height="68" />
    <text class="name" x="215" y="271">Хранилища</text>
    <text class="detail" x="215" y="294">Business DB · Vector · Object</text>
    <path class="connection" d="M302 209 V228 H678 V245" marker-end="url(#deploy-arrow)" />
    <rect class="node" x="506" y="247" width="344" height="68" />
    <text class="name" x="678" y="271">Внешние провайдеры</text>
    <text class="detail" x="678" y="294">Платежи · Email</text>
  </svg>
</template>
