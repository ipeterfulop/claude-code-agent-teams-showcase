---
id: chapter-imports
layout: center
---

# Chapter 1 — Imports

Top-5 EU reporter countries per SITC energy category (32, 33, 34, 35), 2021–2025, ranked by per-capita VALUE_EUR with highest and lowest importer callouts.

---
id: imports-32
layout: default
agent_notes: data from data/comext_raw_2021..2025/*.csv filtered to PRODUCT_SITC LIKE '32%'; EU27_2020/EU28/EXT_EU27_2020 aggregate reporters excluded; per-capita = yearly sum(VALUE_EUR) / yearly population from data/eu_population.csv, then summed across 2021–2025; 27 non-zero reporters.
---

# Imports — SITC 32 · Coal, coke and briquettes

Top 5 EU reporter countries, 2021–2025, by per-capita VALUE_EUR

<div class="h-80">
<Bar :data="chartData32" :options="chartOptions32" />
</div>

<div class="grid grid-cols-2 gap-8 mt-4">
  <div class="p-4 rounded border-l-4 border-green-500 bg-green-50">
    <div class="text-xs uppercase tracking-wide text-green-700">Highest imports</div>
    <div class="text-lg font-bold">NL — Netherlands</div>
    <div class="text-sm">1,758 EUR per capita <span class="opacity-60">(2021–2025 total)</span></div>
    <div class="text-xs opacity-70">Absolute: 31,155,185,388 EUR</div>
  </div>
  <div class="p-4 rounded border-l-4 border-red-500 bg-red-50">
    <div class="text-xs uppercase tracking-wide text-red-700">Lowest imports</div>
    <div class="text-lg font-bold">MT — Malta</div>
    <div class="text-sm">7 EUR per capita <span class="opacity-60">(2021–2025 total)</span></div>
    <div class="text-xs opacity-70">Absolute: 3,740,495 EUR</div>
  </div>
</div>

<script setup>
import { Bar } from 'vue-chartjs'
import { Chart as ChartJS, Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale } from 'chart.js'
ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale)

const chartData32 = {
  labels: ['NL — Netherlands', 'SK — Slovakia', 'BE — Belgium', 'FI — Finland', 'AT — Austria'],
  datasets: [{
    label: 'Coal imports — EUR per capita (2021–2025 total)',
    data: [1758.13, 685.96, 596.18, 560.92, 447.61],
    backgroundColor: '#1f78b4'
  }]
}
const chartOptions32 = {
  responsive: true,
  maintainAspectRatio: false,
  indexAxis: 'y',
  plugins: { legend: { display: true } },
  scales: { x: { title: { display: true, text: 'EUR per capita' } } }
}
</script>

---
id: imports-33
layout: default
agent_notes: data from data/comext_raw_2021..2025/*.csv filtered to PRODUCT_SITC LIKE '33%'; EU27_2020/EU28/EXT_EU27_2020 aggregate reporters excluded; per-capita = yearly sum(VALUE_EUR) / yearly population from data/eu_population.csv, then summed across 2021–2025; 27 non-zero reporters.
---

# Imports — SITC 33 · Petroleum, petroleum products and related materials

Top 5 EU reporter countries, 2021–2025, by per-capita VALUE_EUR

<div class="h-80">
<Bar :data="chartData33" :options="chartOptions33" />
</div>

<div class="grid grid-cols-2 gap-8 mt-4">
  <div class="p-4 rounded border-l-4 border-green-500 bg-green-50">
    <div class="text-xs uppercase tracking-wide text-green-700">Highest imports</div>
    <div class="text-lg font-bold">NL — Netherlands</div>
    <div class="text-sm">25,824 EUR per capita <span class="opacity-60">(2021–2025 total)</span></div>
    <div class="text-xs opacity-70">Absolute: 458,897,949,220 EUR</div>
  </div>
  <div class="p-4 rounded border-l-4 border-red-500 bg-red-50">
    <div class="text-xs uppercase tracking-wide text-red-700">Lowest imports</div>
    <div class="text-lg font-bold">RO — Romania</div>
    <div class="text-sm">1,888 EUR per capita <span class="opacity-60">(2021–2025 total)</span></div>
    <div class="text-xs opacity-70">Absolute: 36,018,712,043 EUR</div>
  </div>
</div>

<script setup>
import { Bar } from 'vue-chartjs'
import { Chart as ChartJS, Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale } from 'chart.js'
ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale)

const chartData33 = {
  labels: ['NL — Netherlands', 'BE — Belgium', 'CY — Cyprus', 'LU — Luxembourg', 'MT — Malta'],
  datasets: [{
    label: 'Petroleum imports — EUR per capita (2021–2025 total)',
    data: [25824.20, 21810.52, 14282.01, 13044.12, 10867.25],
    backgroundColor: '#33a02c'
  }]
}
const chartOptions33 = {
  responsive: true,
  maintainAspectRatio: false,
  indexAxis: 'y',
  plugins: { legend: { display: true } },
  scales: { x: { title: { display: true, text: 'EUR per capita' } } }
}
</script>

---
id: imports-34
layout: default
agent_notes: data from data/comext_raw_2021..2025/*.csv filtered to PRODUCT_SITC LIKE '34%'; EU27_2020/EU28/EXT_EU27_2020 aggregate reporters excluded; per-capita = yearly sum(VALUE_EUR) / yearly population from data/eu_population.csv, then summed across 2021–2025; 27 non-zero reporters.
---

# Imports — SITC 34 · Gas, natural and manufactured

Top 5 EU reporter countries, 2021–2025, by per-capita VALUE_EUR

<div class="h-80">
<Bar :data="chartData34" :options="chartOptions34" />
</div>

<div class="grid grid-cols-2 gap-8 mt-4">
  <div class="p-4 rounded border-l-4 border-green-500 bg-green-50">
    <div class="text-xs uppercase tracking-wide text-green-700">Highest imports</div>
    <div class="text-lg font-bold">BE — Belgium</div>
    <div class="text-sm">11,809 EUR per capita <span class="opacity-60">(2021–2025 total)</span></div>
    <div class="text-xs opacity-70">Absolute: 138,042,294,967 EUR</div>
  </div>
  <div class="p-4 rounded border-l-4 border-red-500 bg-red-50">
    <div class="text-xs uppercase tracking-wide text-red-700">Lowest imports</div>
    <div class="text-lg font-bold">LU — Luxembourg</div>
    <div class="text-sm">60 EUR per capita <span class="opacity-60">(2021–2025 total)</span></div>
    <div class="text-xs opacity-70">Absolute: 39,460,040 EUR</div>
  </div>
</div>

<script setup>
import { Bar } from 'vue-chartjs'
import { Chart as ChartJS, Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale } from 'chart.js'
ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale)

const chartData34 = {
  labels: ['BE — Belgium', 'NL — Netherlands', 'LT — Lithuania', 'LV — Latvia', 'IT — Italy'],
  datasets: [{
    label: 'Gas imports — EUR per capita (2021–2025 total)',
    data: [11809.31, 4546.33, 3565.62, 2858.89, 2846.20],
    backgroundColor: '#fb9a99'
  }]
}
const chartOptions34 = {
  responsive: true,
  maintainAspectRatio: false,
  indexAxis: 'y',
  plugins: { legend: { display: true } },
  scales: { x: { title: { display: true, text: 'EUR per capita' } } }
}
</script>

---
id: imports-35
layout: default
agent_notes: data from data/comext_raw_2021..2025/*.csv filtered to PRODUCT_SITC LIKE '35%'; EU27_2020/EU28/EXT_EU27_2020 aggregate reporters excluded; per-capita = yearly sum(VALUE_EUR) / yearly population from data/eu_population.csv, then summed across 2021–2025; 25 non-zero reporters — well above the 2-reporter threshold, so no 'insufficient data' fallback needed.
---

# Imports — SITC 35 · Electric current

Top 5 EU reporter countries, 2021–2025, by per-capita VALUE_EUR

<div class="h-80">
<Bar :data="chartData35" :options="chartOptions35" />
</div>

<div class="grid grid-cols-2 gap-8 mt-4">
  <div class="p-4 rounded border-l-4 border-green-500 bg-green-50">
    <div class="text-xs uppercase tracking-wide text-green-700">Highest imports</div>
    <div class="text-lg font-bold">SI — Slovenia</div>
    <div class="text-sm">2,947 EUR per capita <span class="opacity-60">(2021–2025 total)</span></div>
    <div class="text-xs opacity-70">Absolute: 6,232,322,640 EUR</div>
  </div>
  <div class="p-4 rounded border-l-4 border-red-500 bg-red-50">
    <div class="text-xs uppercase tracking-wide text-red-700">Lowest imports</div>
    <div class="text-lg font-bold">ES — Spain</div>
    <div class="text-sm">213 EUR per capita <span class="opacity-60">(2021–2025 total)</span></div>
    <div class="text-xs opacity-70">Absolute: 10,192,602,618 EUR</div>
  </div>
</div>

<script setup>
import { Bar } from 'vue-chartjs'
import { Chart as ChartJS, Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale } from 'chart.js'
ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale)

const chartData35 = {
  labels: ['SI — Slovenia', 'EE — Estonia', 'HU — Hungary', 'LT — Lithuania', 'SK — Slovakia'],
  datasets: [{
    label: 'Electric current imports — EUR per capita (2021–2025 total)',
    data: [2946.82, 2835.41, 2168.39, 1984.59, 1672.31],
    backgroundColor: '#ff7f00'
  }]
}
const chartOptions35 = {
  responsive: true,
  maintainAspectRatio: false,
  indexAxis: 'y',
  plugins: { legend: { display: true } },
  scales: { x: { title: { display: true, text: 'EUR per capita' } } }
}
</script>
