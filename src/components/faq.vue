<script setup lang="ts">
import { Accordion, AccordionContent, AccordionItem, AccordionTrigger } from '@/components/ui/accordion'
import { Card } from '@/components/ui/card'

interface FaqItem {
  question: string
  answer: string
}

// Keep this list in sync with the FAQPage JSON-LD in index.html —
// structured data must match visible content 1:1.
const items: FaqItem[] = [
  {
    question: 'Is GeoHub API free?',
    answer: 'Yes. GeoHub is completely free to use with no limits and no API key required. Simply make HTTP GET requests to the endpoints.'
  },
  {
    question: 'Do I need an API key to use GeoHub?',
    answer: 'No API key is needed. GeoHub is an open REST API — just call the endpoints directly from your app, browser, or curl.'
  },
  {
    question: 'What data does GeoHub return for each country?',
    answer: 'GeoHub returns country name, capital city, population, area (km²), official languages, currencies, calling codes, time zones, coordinates (latitude and longitude), flag emoji, and ISO 3166-1 alpha-2 and alpha-3 codes.'
  },
  {
    question: 'How do I get data for all countries?',
    answer: 'Call GET https://api.geohub.pm/getCountries — it returns a JSON array with data for every country in the database.'
  },
  {
    question: 'Can I filter cities by population?',
    answer: 'Yes. The /getCity endpoint accepts minPopulation and maxPopulation query parameters. For example: https://api.geohub.pm/getCity?country=Spain&minPopulation=100000'
  },
  {
    question: 'Does GeoHub support IP geolocation?',
    answer: 'Yes. The /nearme endpoint returns up to 5 cities closest to your IP-based location, with an optional radius in meters.'
  },
  {
    question: 'What format does GeoHub return data in?',
    answer: 'GeoHub always returns JSON. Responses include all fields immediately with no extra steps.'
  },
  {
    question: 'What is the base URL for GeoHub API?',
    answer: 'The base URL is https://api.geohub.pm — all endpoints are GET requests and require no authentication.'
  }
]
</script>

<template>
  <Card class="gap-0 py-0">
    <Accordion type="single" collapsible :default-value="items[0]!.question">
      <AccordionItem v-for="item in items" :key="item.question" :value="item.question" class="px-5 last:border-b-0">
        <AccordionTrigger class="py-4 text-left hover:no-underline">
          <span class="text-sm">{{ item.question }}</span>
        </AccordionTrigger>
        <AccordionContent>
          <p class="text-sm leading-relaxed text-muted-foreground">{{ item.answer }}</p>
        </AccordionContent>
      </AccordionItem>
    </Accordion>
  </Card>
</template>
