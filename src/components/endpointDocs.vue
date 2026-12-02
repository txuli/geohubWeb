<script setup lang="ts">
import { ref } from 'vue'
import { Accordion, AccordionContent, AccordionItem, AccordionTrigger } from '@/components/ui/accordion'
import { Badge } from '@/components/ui/badge'
import { Card } from '@/components/ui/card'
import { Table, TableBody, TableCell, TableHead, TableHeader, TableRow } from '@/components/ui/table'

interface Param {
  name: string
  type: string
  required: boolean
  description: string
  default?: string
}

interface Endpoint {
  path: string
  description: string
  params: Param[]
  example: string
}

const endpoints: Endpoint[] = [
  {
    path: '/getCountry',
    description: 'Returns full data for a single country matching the given name.',
    example: 'https://api.geohub.pm/getCountry?country=Spain',
    params: [
      { name: 'country', type: 'string', required: true, description: 'Name of the country (case-insensitive).' }
    ]
  },
  {
    path: '/getCountries',
    description: 'Returns all countries in the database.',
    example: 'https://api.geohub.pm/getCountries',
    params: []
  },
  {
    path: '/getRandomCountry',
    description: 'Returns one or more random countries.',
    example: 'https://api.geohub.pm/getRandomCountry?limit=3',
    params: [
      { name: 'limit', type: 'number', required: false, description: 'Number of countries to return.', default: '1 (max 50)' }
    ]
  },
  {
    path: '/getCity',
    description: 'Returns cities filtered by country and optional criteria. Fetches missing data from Wikipedia automatically.',
    example: 'https://api.geohub.pm/getCity?country=Spain&city=Madrid&minPopulation=100000',
    params: [
      { name: 'country', type: 'string', required: true, description: 'Filter cities by country name.' },
      { name: 'city', type: 'string', required: false, description: 'Filter by city name.' },
      { name: 'minPopulation', type: 'number', required: false, description: 'Minimum population threshold.' },
      { name: 'maxPopulation', type: 'number', required: false, description: 'Maximum population threshold.' },
      { name: 'pageSize', type: 'number', required: false, description: 'Number of results per page.', default: 'all (max 1000)' },
      { name: 'page', type: 'number', required: false, description: 'Page number for pagination.', default: '1' },
    ]
  },
  {
    path: '/getrandomCity',
    description: 'Returns one or more random cities.',
    example: 'https://api.geohub.pm/getrandomCity?limit=5',
    params: [
      { name: 'limit', type: 'number', required: false, description: 'Number of cities to return.', default: '1 (max 50)' }
    ]
  },
  {
    path: '/nearme',
    description: 'Returns up to 5 cities closest to your IP-based location.',
    example: 'https://api.geohub.pm/nearme?max=50000',
    params: [
      { name: 'max', type: 'number', required: false, description: 'Search radius in meters.', default: '100000' }
    ]
  },
]

const open = ref<string | undefined>()
</script>

<template>
  <Card class="gap-0 py-0">
    <Accordion v-model="open" type="single" collapsible>
      <AccordionItem v-for="ep in endpoints" :key="ep.path" :value="ep.path" class="px-5 last:border-b-0">
        <AccordionTrigger class="py-4 hover:no-underline">
          <div class="flex min-w-0 flex-wrap items-center gap-2.5">
            <Badge variant="secondary" class="font-mono text-[10px] tracking-wider">GET</Badge>
            <code class="font-mono text-sm text-foreground">{{ ep.path }}</code>
            <span class="hidden truncate text-xs text-muted-foreground sm:inline">{{ ep.description }}</span>
          </div>
        </AccordionTrigger>

        <AccordionContent class="space-y-4">
          <p class="text-xs text-muted-foreground sm:hidden">{{ ep.description }}</p>

          <div>
            <div class="mb-1.5 font-mono text-[10px] tracking-[0.2em] text-muted-foreground uppercase">Example request</div>
            <div class="rounded-md border border-border/60 bg-muted/30 px-3 py-2 font-mono text-xs break-all">
              {{ ep.example }}
            </div>
          </div>

          <div v-if="ep.params.length">
            <div class="mb-1 font-mono text-[10px] tracking-[0.2em] text-muted-foreground uppercase">Parameters</div>
            <Table>
              <TableHeader>
                <TableRow class="hover:bg-transparent">
                  <TableHead class="h-8 px-2 font-mono text-[10px] uppercase">Name</TableHead>
                  <TableHead class="h-8 px-2 font-mono text-[10px] uppercase">Type</TableHead>
                  <TableHead class="h-8 px-2 font-mono text-[10px] uppercase">Required</TableHead>
                  <TableHead class="h-8 px-2 font-mono text-[10px] uppercase">Description</TableHead>
                </TableRow>
              </TableHeader>
              <TableBody>
                <TableRow v-for="param in ep.params" :key="param.name" class="hover:bg-transparent">
                  <TableCell class="px-2 py-2 font-mono text-xs">{{ param.name }}</TableCell>
                  <TableCell class="px-2 py-2 font-mono text-xs text-muted-foreground">{{ param.type }}</TableCell>
                  <TableCell class="px-2 py-2">
                    <Badge
                      variant="outline"
                      class="font-mono text-[10px]"
                      :class="param.required ? 'border-destructive/40 text-destructive' : 'text-muted-foreground'"
                    >
                      {{ param.required ? 'required' : 'optional' }}
                    </Badge>
                  </TableCell>
                  <TableCell class="px-2 py-2 text-xs text-muted-foreground">
                    {{ param.description }}
                    <span v-if="param.default"> Default: {{ param.default }}.</span>
                  </TableCell>
                </TableRow>
              </TableBody>
            </Table>
          </div>

          <p v-else class="text-xs text-muted-foreground">No parameters required.</p>
        </AccordionContent>
      </AccordionItem>
    </Accordion>
  </Card>
</template>
