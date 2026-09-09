<script setup lang="ts">
import { ref } from 'vue'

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

const open = ref<number | null>(0)

function toggle(index: number) {
  open.value = open.value === index ? null : index
}
</script>

<template>
  <div class="space-y-2 font-terminal">
    <div
      v-for="(item, index) in items"
      :key="item.question"
      class="border border-indigo-600/15 rounded-md overflow-hidden"
    >
      <button
        @click="toggle(index)"
        class="w-full flex items-center justify-between px-4 py-3 bg-[#0F0F20] hover:bg-[#161630] transition-colors duration-200 text-left"
      >
        <span class="text-[12px] text-white/70">{{ item.question }}</span>
        <span
          class="text-[#818cf8]/40 text-xs transition-transform duration-200 select-none"
          :class="open === index ? 'rotate-180' : ''"
        >▾</span>
      </button>

      <div v-if="open === index" class="bg-[#0c0c1a] border-t border-indigo-600/10 px-4 py-4">
        <p class="text-[11px] text-white/40 leading-relaxed break-words">{{ item.answer }}</p>
      </div>
    </div>
  </div>
</template>
