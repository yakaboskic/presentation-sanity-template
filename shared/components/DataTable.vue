<script setup lang="ts">
/**
 * A data table from manifest.yaml: a csv, tsv or markdown file declared under
 * `tables:` (or imported from another manifest), read at build time. The deck
 * and the blog show the same cells, and a document that imports the same
 * table shows them too.
 *
 *   <DataTable table="cohort" caption="Cohort characteristics." />
 */
import { computed } from 'vue'
// @ts-expect-error — resolved at build time by @modyfi/vite-plugin-yaml
import manifest from '@project/manifest.yaml'

const props = defineProps<{
  /** Table key under `tables:` in manifest.yaml (or one it imports) */
  table: string
  caption?: string
}>()

type Table = { columns: string[]; rows: string[][]; description?: string }

const tables = (manifest?.tables ?? {}) as Record<string, Table>
const entry = computed<Table | undefined>(() => tables[props.table])
</script>

<template>
  <figure v-if="entry" class="ps-table">
    <table>
      <thead>
        <tr>
          <th v-for="(column, i) in entry.columns" :key="i">{{ column }}</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(row, r) in entry.rows" :key="r">
          <td v-for="(cell, c) in row" :key="c">{{ cell }}</td>
        </tr>
      </tbody>
    </table>
    <figcaption v-if="caption || $slots.default" class="ps-table__caption">
      <slot>{{ caption }}</slot>
    </figcaption>
  </figure>
  <span v-else class="ps-table--missing">??{{ table }}??</span>
</template>

<style scoped>
.ps-table {
  margin: 1.5rem auto;
  overflow-x: auto;
}
.ps-table table {
  width: 100%;
  border-collapse: collapse;
  font-variant-numeric: tabular-nums;
}
.ps-table th,
.ps-table td {
  padding: 0.35em 0.8em;
  text-align: left;
  border-bottom: 1px solid rgba(128, 128, 128, 0.3);
}
.ps-table th {
  font-weight: 600;
  border-bottom-width: 2px;
}
.ps-table__caption {
  margin-top: 0.6rem;
  font-size: 0.86em;
  line-height: 1.5;
  opacity: 0.7;
  text-align: center;
}
.ps-table--missing {
  background: rgba(255, 80, 80, 0.2);
  color: #c00;
}
</style>
