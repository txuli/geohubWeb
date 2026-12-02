<script setup lang="ts">
import { computed, ref } from 'vue'
import { CheckIcon, CopyIcon } from '@lucide/vue'
import { Badge } from '@/components/ui/badge'
import { Button } from '@/components/ui/button'
import { Card } from '@/components/ui/card'
import { requestStore } from '@/store/requests'

const copied = ref(false)
const request = requestStore()

const copy = () => {
  if (!request.response) return
  navigator.clipboard.writeText(JSON.stringify(request.response, null, 2))
  copied.value = true
  setTimeout(() => (copied.value = false), 2000)
}

const highlighted = computed(() => {
  const data = request.response
  if (!data || (Array.isArray(data) && data.length === 0)) return ''
  return JSON.stringify(data, null, 2)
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
  <Transition name="panel">
    <Card v-if="request.status" class="w-full gap-0 overflow-hidden py-0 md:w-1/2">
      <div class="flex items-center justify-between gap-2 border-b border-border/60 bg-muted/30 px-3 py-2">
        <span class="font-mono text-[11px] tracking-wider text-muted-foreground uppercase">JSON</span>
        <div class="flex items-center gap-2">
          <Badge
            variant="outline"
            class="font-mono text-[10px]"
            :class="request.status.includes('20') ? 'border-emerald-500/30 text-emerald-400' : 'border-destructive/40 text-destructive'"
          >
            {{ request.status }}
          </Badge>
          <Button
            v-if="request.response"
            variant="ghost"
            size="icon-xs"
            class="text-muted-foreground"
            :aria-label="copied ? 'Copied' : 'Copy response'"
            @click="copy"
          >
            <CheckIcon v-if="copied" />
            <CopyIcon v-else />
          </Button>
        </div>
      </div>

      <div class="no-scrollbar max-h-96 overflow-auto p-4">
        <pre v-if="highlighted" class="font-mono text-xs leading-relaxed whitespace-pre-wrap" v-html="highlighted" />
        <p v-else class="font-mono text-xs text-muted-foreground">Empty response.</p>
      </div>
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
