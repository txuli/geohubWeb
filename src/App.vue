<script setup lang="ts">
import Header from './components/header.vue'
import MainTitle from './components/mainTitle.vue'
import Stats from './components/stats.vue'
import Terminal from './components/terminal.vue'
import Title from './components/title.vue'
import Queries from './components/queries.vue'
import Response from './components/response.vue'
import ResponseFormatted from './components/responseFormatted.vue'
import ResponseFormattedCity from './components/responseFormattedCity.vue'
import EndpointDocs from './components/endpointDocs.vue'
import Faq from './components/faq.vue'
import Footer from './components/footer.vue'
import { requestStore } from './store/requests'
const request = requestStore()
</script>

<template>
  <div class="relative min-h-screen w-full bg-background">
    <div
      aria-hidden="true"
      class="pointer-events-none absolute inset-0 bg-[linear-gradient(to_right,#ffffff0f_1px,transparent_1px),linear-gradient(to_bottom,#ffffff0f_1px,transparent_1px)] bg-[size:56px_56px] [mask-image:radial-gradient(ellipse_60%_45%_at_50%_0%,#000_60%,transparent_100%)]"
    />

    <Header />

    <main class="relative z-10 mx-auto w-full max-w-6xl px-4 sm:px-6">
      <MainTitle />

      <Terminal />
    </main>

    <Stats />

    <section class="mx-auto w-full max-w-6xl px-4 py-16 sm:px-6 sm:py-20">
      <Title title="LIVE EXPLORER" />
      <Queries />
      <div class="mt-6 flex w-full flex-col gap-4 md:flex-row">
        <Response />
        <ResponseFormatted v-if="!request.responseType || request.responseType === 'country'" />
        <ResponseFormattedCity v-else />
      </div>

      <div class="mt-20">
        <Title title="ENDPOINTS" />
        <div class="mt-4">
          <EndpointDocs />
        </div>
      </div>

      <div class="mt-20">
        <Title title="FAQ" />
        <div class="mt-4">
          <Faq />
        </div>
      </div>
    </section>

    <Footer />
  </div>
</template>
