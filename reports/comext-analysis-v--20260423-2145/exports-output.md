---
id: chapter-exports
layout: center
---

# Chapter 2 — Exports

Top 5 EU reporter countries per SITC energy category (2021–2025), ranked by per-capita VALUE_EUR, with highest and lowest exporter callouts.

---
id: exports-32
layout: default
---

# Exports — SITC 32 · Coal, coke and briquettes

Top 5 EU reporter countries, 2021–2025, by per-capita VALUE_EUR

<div class="h-64">
<Bar :data="chartData" :options="chartOptions" />
</div>

<div class="grid grid-cols-2 gap-8 mt-4">
  <div class="p-4 rounded-lg bg-green-50 border border-green-200">
    <div class="text-sm text-green-700 font-semibold">Highest exports</div>
    <div class="text-xl font-bold text-slate-900">NL — Netherlands</div>
    <div class="text-sm text-slate-700">1,511 EUR per capita (2021–2025 total)</div>
  </div>
  <div class="p-4 rounded-lg bg-slate-50 border border-slate-200">
    <div class="text-sm text-slate-600 font-semibold">Lowest exports</div>
    <div class="text-xl font-bold text-slate-900">MT — Malta</div>
    <div class="text-sm text-slate-700">0.01 EUR per capita (2021–2025 total)</div>
  </div>
</div>

<script setup>
import { Bar } from 'vue-chartjs'
import { Chart as ChartJS, Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale } from 'chart.js'
ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale)
const chartData = {
  labels: ['NL — Netherlands', 'LV — Latvia', 'EE — Estonia', 'PL — Poland', 'CZ — Czechia'],
  datasets: [{
    label: 'EUR per capita (2021–2025 total)',
    data: [1511, 868, 597, 439, 266],
    backgroundColor: '#b2df8a'
  }]
}
const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  indexAxis: 'y',
  plugins: { legend: { display: true } },
  scales: {
    x: { title: { display: true, text: 'EUR per capita' }, ticks: { callback: (v) => v.toLocaleString() } }
  }
}
</script>

---
id: exports-33
layout: default
---

# Exports — SITC 33 · Petroleum, petroleum products and related materials

Top 5 EU reporter countries, 2021–2025, by per-capita VALUE_EUR

<div class="h-64">
<Bar :data="chartData" :options="chartOptions" />
</div>

<div class="grid grid-cols-2 gap-8 mt-4">
  <div class="p-4 rounded-lg bg-green-50 border border-green-200">
    <div class="text-sm text-green-700 font-semibold">Highest exports</div>
    <div class="text-xl font-bold text-slate-900">NL — Netherlands</div>
    <div class="text-sm text-slate-700">25,186 EUR per capita (2021–2025 total)</div>
  </div>
  <div class="p-4 rounded-lg bg-slate-50 border border-slate-200">
    <div class="text-sm text-slate-600 font-semibold">Lowest exports</div>
    <div class="text-xl font-bold text-slate-900">LU — Luxembourg</div>
    <div class="text-sm text-slate-700">50 EUR per capita (2021–2025 total)</div>
  </div>
</div>

<script setup>
import { Bar } from 'vue-chartjs'
import { Chart as ChartJS, Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale } from 'chart.js'
ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale)
const chartData = {
  labels: ['NL — Netherlands', 'BE — Belgium', 'LT — Lithuania', 'CY — Cyprus', 'GR — Greece'],
  datasets: [{
    label: 'EUR per capita (2021–2025 total)',
    data: [25186, 17861, 7884, 7817, 6360],
    backgroundColor: '#33a02c'
  }]
}
const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  indexAxis: 'y',
  plugins: { legend: { display: true } },
  scales: {
    x: { title: { display: true, text: 'EUR per capita' }, ticks: { callback: (v) => v.toLocaleString() } }
  }
}
</script>

---
id: exports-34
layout: default
---

# Exports — SITC 34 · Gas, natural and manufactured

Top 5 EU reporter countries, 2021–2025, by per-capita VALUE_EUR

<div class="h-64">
<Bar :data="chartData" :options="chartOptions" />
</div>

<div class="grid grid-cols-2 gap-8 mt-4">
  <div class="p-4 rounded-lg bg-green-50 border border-green-200">
    <div class="text-sm text-green-700 font-semibold">Highest exports</div>
    <div class="text-xl font-bold text-slate-900">BE — Belgium</div>
    <div class="text-sm text-slate-700">8,228 EUR per capita (2021–2025 total)</div>
  </div>
  <div class="p-4 rounded-lg bg-slate-50 border border-slate-200">
    <div class="text-sm text-slate-600 font-semibold">Lowest exports</div>
    <div class="text-xl font-bold text-slate-900">CY — Cyprus</div>
    <div class="text-sm text-slate-700">0.0001 EUR per capita (2021–2025 total)</div>
  </div>
</div>

<script setup>
import { Bar } from 'vue-chartjs'
import { Chart as ChartJS, Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale } from 'chart.js'
ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale)
const chartData = {
  labels: ['BE — Belgium', 'LV — Latvia', 'EE — Estonia', 'LT — Lithuania', 'DK — Denmark'],
  datasets: [{
    label: 'EUR per capita (2021–2025 total)',
    data: [8228, 1472, 1471, 1093, 843],
    backgroundColor: '#66c2a5'
  }]
}
const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  indexAxis: 'y',
  plugins: { legend: { display: true } },
  scales: {
    x: { title: { display: true, text: 'EUR per capita' }, ticks: { callback: (v) => v.toLocaleString() } }
  }
}
</script>

---
id: exports-35
layout: default
---

# Exports — SITC 35 · Electric current

Top 5 EU reporter countries, 2021–2025, by per-capita VALUE_EUR

<div class="h-64">
<Bar :data="chartData" :options="chartOptions" />
</div>

<div class="grid grid-cols-2 gap-8 mt-4">
  <div class="p-4 rounded-lg bg-green-50 border border-green-200">
    <div class="text-sm text-green-700 font-semibold">Highest exports</div>
    <div class="text-xl font-bold text-slate-900">SI — Slovenia</div>
    <div class="text-sm text-slate-700">4,336 EUR per capita (2021–2025 total)</div>
  </div>
  <div class="p-4 rounded-lg bg-slate-50 border border-slate-200">
    <div class="text-sm text-slate-600 font-semibold">Lowest exports</div>
    <div class="text-xl font-bold text-slate-900">MT — Malta</div>
    <div class="text-sm text-slate-700">16 EUR per capita (2021–2025 total)</div>
  </div>
</div>

<script setup>
import { Bar } from 'vue-chartjs'
import { Chart as ChartJS, Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale } from 'chart.js'
ChartJS.register(Title, Tooltip, Legend, BarElement, CategoryScale, LinearScale)
const chartData = {
  labels: ['SI — Slovenia', 'EE — Estonia', 'SK — Slovakia', 'AT — Austria', 'DK — Denmark'],
  datasets: [{
    label: 'EUR per capita (2021–2025 total)',
    data: [4336, 1973, 1733, 1677, 1468],
    backgroundColor: '#1b9e77'
  }]
}
const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  indexAxis: 'y',
  plugins: { legend: { display: true } },
  scales: {
    x: { title: { display: true, text: 'EUR per capita' }, ticks: { callback: (v) => v.toLocaleString() } }
  }
}
</script>
