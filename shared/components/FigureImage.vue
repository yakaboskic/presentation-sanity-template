<script setup lang="ts">
/**
 * A figure from manifest.yaml, resolved to
 * `<BASE_URL>figures/<figure>.<format>` — the same file the deck references,
 * so a diagram is drawn once and printed twice. Either an Excalidraw source
 * exported by `presentation-sanity build-figures`, or a finished figure the
 * manifest imports from elsewhere (a shared folder, a paper).
 *
 *   <FigureImage figure="architecture" caption="The build pipeline." />
 *
 * The file extension comes from the figure's `format` in the manifest (an
 * imported figure's is filled in from its file), then defaults to svg.
 * Exports default to transparent SVG, which reads correctly on light and
 * dark backgrounds without a second export.
 */
import { computed } from 'vue'
// @ts-expect-error — resolved at build time by @modyfi/vite-plugin-yaml
import manifest from '@project/manifest.yaml'

const props = withDefaults(
  defineProps<{
    /** Figure key under `figures:` in manifest.yaml (or one it imports) */
    figure: string
    /** File extension, when it isn't the one the manifest says */
    format?: string
    caption?: string
    alt?: string
    width?: string
  }>(),
  { width: '100%' },
)

const figures = (manifest?.figures ?? {}) as Record<string, { format?: string }>
const extension = computed(() => props.format ?? figures[props.figure]?.format ?? 'svg')

const src = computed(
  () => `${import.meta.env.BASE_URL}figures/${props.figure}.${extension.value}`,
)
</script>

<template>
  <figure class="ps-figure" :style="{ maxWidth: width }">
    <img class="ps-figure__img" :src="src" :alt="alt ?? caption ?? figure" />
    <figcaption v-if="caption || $slots.default" class="ps-figure__caption">
      <slot>{{ caption }}</slot>
    </figcaption>
  </figure>
</template>

<style scoped>
.ps-figure {
  margin: 2rem auto;
}
.ps-figure__img {
  display: block;
  width: 100%;
  height: auto;
}
.ps-figure__caption {
  margin-top: 0.6rem;
  font-size: 0.86em;
  line-height: 1.5;
  opacity: 0.7;
  text-align: center;
}
</style>
