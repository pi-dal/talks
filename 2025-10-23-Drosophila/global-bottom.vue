<script setup lang="ts">
import { computed } from 'vue'
import { useNav } from '@slidev/client'

const nav = useNav()

const pageLabel = computed(() => {
  const page = nav.currentPage.value ?? 0
  const totalSlides = nav.total.value ?? 0
  const adjustedTotal = Math.max(0, totalSlides - 1)
  if (page <= 1 || adjustedTotal <= 0)
    return ''
  const adjustedPage = page - 1
  return `${adjustedPage}/${adjustedTotal}`
})

const footerLeft = computed(() => {
  const slideFrontmatter = nav.currentSlideRoute.value?.meta?.slide?.frontmatter as Record<string, any> | undefined
  return slideFrontmatter?.footerLeft ?? ''
})
</script>

<template>
  <div class="slide-footer pointer-events-none fixed inset-x-0 bottom-3 px-6 md:px-12 text-xs md:text-sm flex items-end justify-between text-neutral-500 dark:text-neutral-400">
    <div class="footer-left pointer-events-auto">
      <slot name="left">
        <span v-if="footerLeft">{{ footerLeft }}</span>
      </slot>
    </div>
    <div class="footer-right pointer-events-auto font-semibold tracking-wide">
      <slot name="right">
        <span v-if="pageLabel">{{ pageLabel }}</span>
      </slot>
    </div>
  </div>
</template>

<style scoped>
.slide-footer {
  min-height: 1.5rem;
}
</style>
