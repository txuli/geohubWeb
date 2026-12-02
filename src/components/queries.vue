<script setup lang="ts">
import { onMounted, reactive, ref } from 'vue'
import { SendIcon } from '@lucide/vue'
import { Badge } from '@/components/ui/badge'
import { Button } from '@/components/ui/button'
import { Card, CardContent } from '@/components/ui/card'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { API_BASE } from '@/config'
import { requestStore } from '@/store/requests'

const request = requestStore()

interface Param {
  name: string
  required: boolean
  type: 'string' | 'number'
  placeholder: string
}

interface Endpoint {
  path: string
  description: string
  params: Param[]
  category: 'country' | 'city'
}

const endpoints: Endpoint[] = [
  {
    path: '/getCountry',
    description: 'Single country by name',
    category: 'country',
    params: [{ name: 'country', required: true, type: 'string', placeholder: 'e.g. Spain' }]
  },
  {
    path: '/getCountries',
    description: 'All countries',
    category: 'country',
    params: []
  },
  {
    path: '/getRandomCountry',
    description: 'Random countries',
    category: 'country',
    params: [{ name: 'limit', required: false, type: 'number', placeholder: '1 – 50' }]
  },
  {
    path: '/getCity',
    description: 'Cities with filters',
    category: 'city',
    params: [
      { name: 'country', required: true, type: 'string', placeholder: 'e.g. Spain' },
      { name: 'city', required: false, type: 'string', placeholder: 'e.g. Madrid' },
      { name: 'minPopulation', required: false, type: 'number', placeholder: 'min pop' },
      { name: 'maxPopulation', required: false, type: 'number', placeholder: 'max pop' },
      { name: 'pageSize', required: false, type: 'number', placeholder: 'page size' },
      { name: 'page', required: false, type: 'number', placeholder: 'page' },
    ]
  },
  {
    path: '/getrandomCity',
    description: 'Random cities',
    category: 'city',
    params: [{ name: 'limit', required: false, type: 'number', placeholder: '1 – 50' }]
  },
  {
    path: '/nearme',
    description: 'Cities nearest to your IP',
    category: 'city',
    params: [{ name: 'max', required: false, type: 'number', placeholder: 'radius in meters' }]
  },
]

const selected = ref<Endpoint>(endpoints[0]!)
const paramValues = reactive<Record<string, string>>({})
const suggestions = ref<string[]>([])

onMounted(loadSuggestions)

async function loadSuggestions() {
  const data = await (await fetch(`${API_BASE}/getRandomCountry?limit=6`)).json() as { country?: string }[]
  suggestions.value = data.map(d => d.country ?? '').filter(Boolean)
}

function selectEndpoint(ep: Endpoint) {
  selected.value = ep
  Object.keys(paramValues).forEach(k => delete paramValues[k])
  request.endpoint = ep.path
}

async function sendRequest() {
  const params = new URLSearchParams()
  for (const p of selected.value.params) {
    const val = paramValues[p.name]
    if (val) params.set(p.name, val)
  }
  const qs = params.toString()
  const url = `${API_BASE}${selected.value.path}${qs ? '?' + qs : ''}`
  const res = await fetch(url)
  request.status = String(res.status)
  request.response = await res.json()
  request.endpoint = selected.value.path
  request.selection = paramValues['country'] ?? ''
  request.responseType = selected.value.category
}

const hasCountryParam = (ep: Endpoint) => ep.params.some(p => p.name === 'country')
</script>

<template>
  <div class="mt-5 space-y-5">
    <div>
      <h2 class="font-heading text-3xl">Test it now</h2>
      <p class="mt-1 text-sm text-muted-foreground">Pick an endpoint, fill the params and see the response.</p>
    </div>

    <!-- Endpoint selector -->
    <div class="flex flex-wrap gap-2">
      <Button
        v-for="ep in endpoints"
        :key="ep.path"
        size="sm"
        :variant="selected.path === ep.path ? 'secondary' : 'outline'"
        class="font-mono text-xs"
        @click="selectEndpoint(ep)"
      >
        {{ ep.path }}
      </Button>
    </div>

    <Card>
      <CardContent class="space-y-5">
        <div class="flex flex-wrap items-center gap-2">
          <Badge variant="secondary" class="font-mono text-[10px] tracking-wider">GET</Badge>
          <code class="font-mono text-sm text-foreground">{{ selected.path }}</code>
          <span class="text-xs text-muted-foreground">— {{ selected.description }}</span>
        </div>

        <div v-if="selected.params.length" class="space-y-4">
          <div
            class="grid gap-3"
            :class="selected.params.length > 2 ? 'grid-cols-2 sm:grid-cols-3' : 'grid-cols-1 sm:grid-cols-2'"
          >
            <div v-for="param in selected.params" :key="param.name" class="flex flex-col gap-2">
              <Label :for="`param-${param.name}`" class="font-mono text-[11px] tracking-wide text-muted-foreground uppercase">
                {{ param.name }}<span v-if="param.required" class="text-destructive">*</span>
              </Label>
              <Input
                :id="`param-${param.name}`"
                v-model="paramValues[param.name]"
                :placeholder="param.placeholder"
                :type="param.type === 'number' ? 'number' : 'text'"
                class="font-mono text-xs"
                @keydown.enter="sendRequest"
              />
            </div>
          </div>

          <div v-if="hasCountryParam(selected)" class="flex flex-wrap gap-1.5">
            <Button
              v-for="s in suggestions"
              :key="s"
              size="xs"
              :variant="paramValues['country'] === s ? 'secondary' : 'ghost'"
              class="rounded-full text-[11px]"
              @click="paramValues['country'] = s"
            >
              {{ s }}
            </Button>
          </div>
        </div>

        <p v-else class="text-xs text-muted-foreground">No parameters required.</p>

        <Button @click="sendRequest">
          Send request
          <SendIcon />
        </Button>
      </CardContent>
    </Card>
  </div>
</template>
