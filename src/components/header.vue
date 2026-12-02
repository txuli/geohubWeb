<script setup lang="ts">
import { Button } from '@/components/ui/button'
</script>

<template>
  <header class="sticky top-0 z-50 w-full border-b border-border/60 bg-background/80 backdrop-blur-md">
    <nav class="mx-auto flex h-16 w-full max-w-6xl items-center justify-between px-4 sm:px-6">
      <a href="#top" class="flex items-center gap-2">
        <img src="/geohub-logo.svg" alt="GeoHub" class="h-9 w-auto" />
      </a>

      <div class="flex items-center gap-1">
        <Button as="a" href="#live-explorer" variant="ghost" size="sm" class="text-muted-foreground">
          Explore
        </Button>
        <Button as="a" href="#endpoints" variant="ghost" size="sm" class="text-muted-foreground">
          Docs
        </Button>
        <Button as="a" href="#live-explorer" size="sm" class="ml-2">
          Try the API
        </Button>
      </div>
    </nav>
  </header>
</template>
