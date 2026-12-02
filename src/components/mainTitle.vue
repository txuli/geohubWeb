<script setup lang="ts">
import { ArrowRightIcon } from '@lucide/vue'
import { Badge } from '@/components/ui/badge'
import { Button } from '@/components/ui/button'
</script>

<template>
  <section id="top" class="relative flex flex-col items-center justify-center px-2 pb-14 pt-20 text-center sm:pt-28">
    <div class="fade-up" style="animation-delay: 0ms">
      <Badge variant="outline" class="gap-2 rounded-full border-border bg-card/60 px-3 py-1 text-xs font-normal text-muted-foreground">
        <span class="size-1.5 rounded-full bg-emerald-400" />
        All systems operational
      </Badge>
    </div>

    <h1 class="fade-up mt-8 max-w-3xl font-heading text-5xl leading-[1.05] tracking-tight text-foreground sm:text-6xl md:text-7xl" style="animation-delay: 100ms">
      Every country.
      <span class="block text-primary italic">Every city.</span>
    </h1>

    <p class="fade-up mt-6 max-w-xl text-balance text-base leading-relaxed text-muted-foreground" style="animation-delay: 180ms">
      A modern REST API for geographic data — population, coordinates, time zones and more,
      in milliseconds. Free, no API key.
    </p>

    <div class="fade-up mt-9 flex flex-col gap-3 sm:flex-row" style="animation-delay: 260ms">
      <Button as="a" href="#live-explorer" size="lg" class="px-5">
        Try the API
        <ArrowRightIcon />
      </Button>
      <Button as="a" href="#endpoints" size="lg" variant="outline" class="px-5">
        Read the docs
      </Button>
    </div>
  </section>
</template>

<style scoped>
@keyframes fadeUp {
  from {
    opacity: 0;
    transform: translateY(16px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.fade-up {
  opacity: 0;
  animation: fadeUp 0.6s ease forwards;
}

@media (prefers-reduced-motion: reduce) {
  .fade-up {
    opacity: 1;
    animation: none;
  }
}
</style>
