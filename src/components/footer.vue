<script setup lang="ts">
const year = new Date().getFullYear()

const apiLinks = [
  { label: '/getCountry', href: '#endpoints' },
  { label: '/getCity', href: '#endpoints' },
  { label: '/nearme', href: '#endpoints' },
]

const resources = [
  { label: 'Live Explorer', href: '#live-explorer' },
  { label: 'Documentation', href: '#endpoints' },
  { label: 'FAQ', href: '#faq' },
  { label: 'GitHub', href: 'https://github.com/txuli/geohub', external: true },
]
</script>

<template>
  <footer class="relative z-10 border-t border-border/60 bg-card/20">
    <div class="mx-auto w-full max-w-6xl px-4 py-14 sm:px-6">
      <div class="flex flex-col justify-between gap-10 md:flex-row">
        <div class="max-w-xs space-y-3">
          <h2 class="font-heading text-2xl text-foreground">GeoHub</h2>
          <p class="text-sm leading-relaxed text-muted-foreground">
            A modern REST API for geographic data — countries, cities, coordinates and more.
          </p>
          <div class="flex items-center gap-2">
            <span class="size-1.5 rounded-full bg-emerald-400" />
            <span class="font-mono text-[10px] tracking-widest text-muted-foreground uppercase">
              All systems operational
            </span>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-10">
          <div class="space-y-3">
            <div class="font-mono text-[10px] tracking-[0.2em] text-muted-foreground uppercase">API</div>
            <a
              v-for="link in apiLinks"
              :key="link.label"
              :href="link.href"
              class="block font-mono text-xs text-muted-foreground transition-colors hover:text-foreground"
            >
              {{ link.label }}
            </a>
          </div>

          <div class="space-y-3">
            <div class="font-mono text-[10px] tracking-[0.2em] text-muted-foreground uppercase">Resources</div>
            <a
              v-for="link in resources"
              :key="link.label"
              :href="link.href"
              :target="link.external ? '_blank' : undefined"
              :rel="link.external ? 'noreferrer' : undefined"
              class="block text-xs text-muted-foreground transition-colors hover:text-foreground"
            >
              {{ link.label }}
            </a>
          </div>
        </div>
      </div>

      <div class="mt-12 flex flex-col items-center justify-between gap-3 border-t border-border/60 pt-6 sm:flex-row">
        <span class="text-xs text-muted-foreground">© {{ year }} GeoHub. Open source.</span>
        <code class="font-mono text-[10px] text-muted-foreground">api.geohub.pm</code>
      </div>
    </div>
  </footer>
</template>
