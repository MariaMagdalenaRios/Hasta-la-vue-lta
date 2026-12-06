<script setup lang="ts">
import { computed } from 'vue'
import type { TourLog } from '@utpost/shared'

const props = defineProps<{
  logs: TourLog[]
}>()

const width = 600
const height = 200
const padding = 30

const elevations = computed(() =>
  props.logs
    .map(log => log.elevation_m)
    .filter((value): value is number => value !== null)
)

const minElevation = computed(() => Math.min(...elevations.value))
const maxElevation = computed(() => Math.max(...elevations.value))

const points = computed(() => {
  const values = elevations.value
  const range = maxElevation.value - minElevation.value || 1

  return values.map((value, index) => {
    const x = padding + (index / Math.max(values.length - 1, 1)) * (width - padding * 2)
    const y = height - padding - ((value - minElevation.value) / range) * (height - padding * 2)

    return `${x},${y}`
  }).join(' ')
})
</script>

<template>
  <section class="elevation-profile">
    <h2>Höjdprofil</h2>

    <p v-if="elevations.length === 0">
      Inga höjddata tillgängliga.
    </p>

    <div v-else>
      <svg
        :viewBox="`0 0 ${width} ${height}`"
        class="chart"
        role="img"
        :aria-label="`Turens höjdprofil med ${elevations.length} höjdmätningar. Lägsta höjd ${minElevation} meter, högsta höjd ${maxElevation} meter.`"
      >
        <line
          :x1="padding"
          :y1="height - padding"
          :x2="width - padding"
          :y2="height - padding"
          stroke="#ccc"
        />

        <circle
          v-if="elevations.length === 1"
          :cx="padding"
          :cy="height - padding"
          r="4"
          fill="#388e3c"
        />

        <polyline
          v-else
          :points="points"
          fill="none"
          stroke="#388e3c"
          stroke-width="2"
          stroke-linejoin="round"
        />
      </svg>

      <p class="muted">
        Lägsta höjd: {{ minElevation }} m ·
        Högsta höjd: {{ maxElevation }} m
      </p>
    </div>
  </section>
</template>

<style scoped>
.elevation-profile {
  border: 1px solid #ddd;
  border-radius: 1em;
  padding: 1em;
  margin: 1em 0;
}

.chart {
  display: block;
  width: 100%;
  height: auto;
}

.muted {
  color: #777;
  font-size: 14px;
}
</style>