<script setup lang="ts">
defineProps({
  title: [String, Boolean],
})
</script>

<template>
  <div
    :id="String(title).toLowerCase().replace(/\s+/g, '-')"
    class="flex scroll-mt-24 items-center gap-3"
  >
    <span class="size-1.5 rounded-full bg-primary" />
    <span class="font-mono text-xs tracking-[0.2em] text-muted-foreground uppercase">{{ title }}</span>
    <span class="h-px flex-1 bg-border/70" />
  </div>
</template>
