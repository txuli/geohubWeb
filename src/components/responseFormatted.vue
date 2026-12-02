<script setup lang="ts">
import { computed } from 'vue'
import { Card } from '@/components/ui/card'
import { requestStore } from '@/store/requests'

const request = requestStore()

const iso2 = computed(() => request.response?.iso2 ?? '')
const name = computed(() => request.response?.country ?? '')
const continent = computed(() => request.response?.continent ?? '')
const capital = computed(() => request.response?.CapitalLabel ?? '')
const continentLabel = computed(() => request.response?.continentLabel ?? '')
const lat = computed(() => request.response?.lat?.toFixed(4) ?? '')
const lon = computed(() => request.response?.lon?.toFixed(4) ?? '')
const population = computed(() => request.response?.population?.toLocaleString('en') ?? '')
const lifeExpectancy = computed(() => request.response?.lifeExpectancy?.toFixed(1) ?? '')
</script>

<template>
  <Transition name="panel">
    <Card
      v-if="request.status && request.response && !Array.isArray(request.response) && request.responseType === 'country'"
      class="w-full gap-0 overflow-hidden py-0 md:w-1/2"
    >
      <div class="flex items-center gap-4 border-b border-border/60 p-5">
        <country-flag :country="iso2" size="big" class="rounded-md" />
        <div class="min-w-0">
          <div class="truncate font-heading text-xl leading-tight">{{ name }}</div>
          <div class="mt-1 font-mono text-[10px] tracking-[0.2em] text-muted-foreground uppercase">
            {{ continentLabel || continent }}
          </div>
        </div>
      </div>

      <dl class="grid grid-cols-2">
        <div class="border-t border-border/60 p-4 even:border-l">
          <dt class="font-mono text-[10px] tracking-[0.15em] text-muted-foreground uppercase">Capital</dt>
          <dd class="mt-1 truncate text-sm">{{ capital || '—' }}</dd>
        </div>
        <div class="border-t border-border/60 p-4 even:border-l">
          <dt class="font-mono text-[10px] tracking-[0.15em] text-muted-foreground uppercase">Population</dt>
          <dd class="mt-1 font-mono text-sm">{{ population || '—' }}</dd>
        </div>
        <div class="border-t border-border/60 p-4 even:border-l">
          <dt class="font-mono text-[10px] tracking-[0.15em] text-muted-foreground uppercase">Coordinates</dt>
          <dd class="mt-1 font-mono text-sm">
            <span v-if="lat && lon">{{ lat }}° / {{ lon }}°</span>
            <span v-else class="text-muted-foreground">—</span>
          </dd>
        </div>
        <div class="border-t border-border/60 p-4 even:border-l">
          <dt class="font-mono text-[10px] tracking-[0.15em] text-muted-foreground uppercase">Life expectancy</dt>
          <dd class="mt-1 font-mono text-sm">
            <span v-if="lifeExpectancy">{{ lifeExpectancy }} yrs</span>
            <span v-else class="text-muted-foreground">—</span>
          </dd>
        </div>
      </dl>
    </Card>
  </Transition>
</template>

<style scoped>
.panel-enter-active {
  transition: opacity 0.3s ease, transform 0.3s ease;
}
.panel-enter-from {
  opacity: 0;
  transform: translateY(8px);
}
</style>
