<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { CheckIcon, CopyIcon } from '@lucide/vue'
import { Button } from '@/components/ui/button'
import { Card } from '@/components/ui/card'
import { API_BASE } from '@/config'

const copied = ref(false)
const response = ref(null)
const endpoint = ref<string | null>(null)
const domain = API_BASE.replace('https://', '') + '/'

const copy = () => {
  if (!response.value) return
  navigator.clipboard.writeText(JSON.stringify(response.value, null, 2))
  copied.value = true
  setTimeout(() => (copied.value = false), 2000)
}

onMounted(async () => {
  const number = Math.floor(Math.random() * 3)
  switch (number) {
    case 0:
      response.value = await (await fetch(`${API_BASE}/nearme`)).json()
      endpoint.value = domain + 'nearme'
      break
    case 1:
      response.value = await (await fetch(`${API_BASE}/getCountry?country=Spain`)).json()
      endpoint.value = domain + 'getCountry?country=Spain'
      break
    case 2:
      response.value = await (await fetch(`${API_BASE}/getCity?city=valencia&country=spain`)).json()
      endpoint.value = domain + 'getCity?city=valencia&country=spain'
  }
})

const highlighted = computed(() => {
  if (!response.value) return ''
  return JSON.stringify(response.value, null, 2)
    .replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;')
    .replace(/("(\\u[a-zA-Z0-9]{4}|\\[^u]|[^\\"])*"(\s*:)?|\b(true|false|null)\b|-?\d+(?:\.\d*)?(?:[eE][+\-]?\d+)?)/g, (match) => {
      if (/^"/.test(match)) {
        if (/:$/.test(match)) return `<span style="color:#a5b4fc">${match}</span>`
        return `<span style="color:#6ee7b7">${match}</span>`
      }
      if (/true|false/.test(match)) return `<span style="color:#f0abfc">${match}</span>`
      if (/null/.test(match)) return `<span style="color:#a1a1aa">${match}</span>`
      return `<span style="color:#fcd34d">${match}</span>`
    })
})
</script>

<template>
  <div class="mx-auto w-full max-w-4xl">
    <Card class="gap-0 overflow-hidden py-0 shadow-2xl shadow-black/40">
      <div class="flex items-center gap-3 border-b border-border/60 bg-muted/40 px-3 py-2.5">
        <div class="hidden gap-1.5 sm:flex" aria-hidden="true">
          <span class="size-2.5 rounded-full bg-destructive/60" />
          <span class="size-2.5 rounded-full bg-amber-400/60" />
          <span class="size-2.5 rounded-full bg-emerald-400/60" />
        </div>
        <code class="truncate rounded-md bg-background/60 px-2 py-1 font-mono text-xs text-muted-foreground">
          {{ endpoint ?? 'api.geohub.pm' }}
        </code>
        <Button
          v-if="response"
          variant="ghost"
          size="xs"
          class="ml-auto font-mono text-xs text-muted-foreground"
          @click="copy"
        >
          <CheckIcon v-if="copied" />
          <CopyIcon v-else />
          {{ copied ? 'copied' : 'copy' }}
        </Button>
      </div>

      <div class="no-scrollbar h-80 overflow-auto p-4">
        <pre v-if="response" class="font-mono text-xs leading-relaxed whitespace-pre-wrap" v-html="highlighted" />
        <span v-else class="font-mono text-xs text-muted-foreground">loading…</span>
      </div>
    </Card>
  </div>
</template>
