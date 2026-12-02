<script setup lang="ts">
import { computed } from 'vue'
import { MapPinIcon } from '@lucide/vue'
import { Card } from '@/components/ui/card'
import { requestStore } from '@/store/requests'
import type { CityResponse } from '@/types/requestType'

const request = requestStore()

const city = computed(() => {
  const r = request.response
  if (!r) return null
  return (Array.isArray(r) ? r[0] : r) as CityResponse
})

const cityName = computed(() => city.value?.cityLabel || city.value?.city || '')
const population = computed(() => city.value?.population?.toLocaleString('en') ?? '')
const lon = computed(() => city.value?.location?.coordinates[0]?.toFixed(4) ?? '')
const lat = computed(() => city.value?.location?.coordinates[1]?.toFixed(4) ?? '')
const countryName = computed(() => {
  const c = city.value?.country
  if (!c) return ''
  if (typeof c === 'string') return c
  return c.country ?? ''
})
</script>

<template>
  <Transition name="panel">
    <Card v-if="request.endpoint != '/nearme'" class="w-full gap-0 overflow-hidden py-0 md:w-1/2">
      <div class="flex items-center gap-4 border-b border-border/60 p-5">
        <div class="flex size-11 shrink-0 items-center justify-center rounded-md border border-border/60 bg-muted/40">
          <MapPinIcon class="size-5 text-muted-foreground" />
        </div>
        <div class="min-w-0">
          <div class="truncate font-heading text-xl leading-tight">{{ cityName || '—' }}</div>
          <div class="mt-1 font-mono text-[10px] tracking-[0.2em] text-muted-foreground uppercase">
            {{ countryName }}
          </div>
        </div>
      </div>

      <dl class="grid grid-cols-2">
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
