<script setup lang="ts">
const stats = [
  { value: '250', label: 'countries', color: 'text-primary' },
  { value: '150k', label: 'cities', color: 'text-emerald-400' },
  { value: '50ms', label: 'avg response', color: 'text-amber-400' },
]
</script>

<template>
  <section class="relative z-10 border-y border-border/60 bg-card/30">
    <div class="mx-auto grid w-full max-w-6xl grid-cols-1 divide-y divide-border/60 px-4 sm:grid-cols-3 sm:divide-x sm:divide-y-0 sm:px-6">
      <div
        v-for="stat in stats"
        :key="stat.label"
        class="flex flex-col items-center justify-center gap-1 py-8"
      >
        <div class="font-heading text-3xl" :class="stat.color">{{ stat.value }}</div>
        <div class="text-xs tracking-wider text-muted-foreground uppercase">{{ stat.label }}</div>
      </div>
    </div>
  </section>
</template>
