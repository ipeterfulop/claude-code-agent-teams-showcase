---
theme: default
class: text-slate-900
highlighter: shiki
lineNumbers: true
transition: slide-left
mdc: true
aspectRatio: 16/9
canvasWidth: 980
colorSchema: light
---

---
layout: two-cols
id: cover
---

::default::

<div class="flex flex-col justify-center h-full pr-8">

# EU Energy Trade — A COMEXT Deep Dive

<div class="text-xl opacity-70 mt-4">

Per-capita imports, exports, and a Hungary spotlight across SITC 32–35, 2021–2025, built on Eurostat's `ext_go_detail` dataset.

</div>

</div>

::right::

<div class="flex items-center justify-center h-full">
  <div class="i-mdi:chart-line text-[20rem] opacity-5" />
</div>

---
layout: center
id: describe-the-data
---

# Meet the Dataset

<div class="text-xl opacity-70 mt-4 max-w-3xl mx-auto">

We're working with Eurostat COMEXT's `ext_go_detail` — the EU's most granular international trade-in-goods table, pulled straight from the bulk download API. Acquisition itself was AI-assisted: one subagent per year unpacked the five annual archives in parallel while another fetched EU-27 population data alongside.

</div>

---
layout: center
id: population-context
---

# Why Per-Capita Matters

<div class="text-lg opacity-70 mt-2 max-w-3xl mx-auto">

Raw EUR totals flatter big countries; dividing each reporter's trade by its population lets Luxembourg and Malta compete on the same chart as Germany and France.

</div>

<div class="grid grid-cols-3 gap-x-8 gap-y-1 mt-6 text-sm max-w-4xl mx-auto">

| Country | Population (2025) |
| --- | ---: |
| AT · Austria | 9,197,213 |
| BE · Belgium | 11,883,495 |
| BG · Bulgaria | 6,437,360 |
| HR · Croatia | 3,874,350 |
| CY · Cyprus | 982,966 |
| CZ · Czechia | 10,909,500 |
| DK · Denmark | 5,992,734 |
| EE · Estonia | 1,369,995 |
| FI · Finland | 5,635,971 |

| Country | Population (2025) |
| --- | ---: |
| FR · France | 68,882,600 |
| DE · Germany | 83,577,140 |
| EL · Greece | 10,372,335 |
| HU · Hungary | 9,539,502 |
| IE · Ireland | 5,440,278 |
| IT · Italy | 58,943,464 |
| LV · Latvia | 1,860,565 |
| LT · Lithuania | 2,890,664 |
| LU · Luxembourg | 681,973 |

| Country | Population (2025) |
| --- | ---: |
| MT · Malta | 574,250 |
| NL · Netherlands | 18,044,027 |
| PL · Poland | 36,497,495 |
| PT · Portugal | 10,749,635 |
| RO · Romania | 19,043,151 |
| SK · Slovakia | 5,419,451 |
| SI · Slovenia | 2,130,850 |
| ES · Spain | 49,128,297 |
| SE · Sweden | 10,587,710 |

</div>

---
layout: center
id: data-quality-aspects
---

# Data Quality Snapshot

<div class="text-lg opacity-70 mt-2 max-w-3xl mx-auto">

1.6 million rows across 18 columns (after scoping to SITC 32–35 energy categories), covering 2021–2025, with zero missing values on the fields we rank by.

</div>

<div class="mt-6 max-w-3xl mx-auto text-sm">

| Aspect | Value |
| --- | --- |
| Total rows (in scope) | 1,617,089 |
| Columns | 18 (`REPORTER`, `PARTNER`, `TRADE_TYPE`, `PRODUCT_NC`, `PRODUCT_SITC`, `PRODUCT_CPA21`, `PRODUCT_CPA22`, `PRODUCT_BEC`, `PRODUCT_BEC5`, `PRODUCT_SECTION`, `FLOW`, `STAT_PROCEDURE`, `SUPPL_UNIT`, `PERIOD`, `VALUE_EUR`, `VALUE_NAC`, `QUANTITY_KG`, `QUANTITY_SUPPL_UNIT`) |
| Year coverage | 2021 – 2025 |
| Distinct reporters | 27 |
| Distinct SITC codes (in scope) | 44 |
| Missing `VALUE_EUR` | 0.00% |
| Missing `QUANTITY_KG` | 0.00% |

</div>

---
layout: center
id: describe-the-analysis
---

# The Road Ahead

<div class="text-xl opacity-70 mt-4 max-w-3xl mx-auto">

Three chapters follow — Imports, Exports, and a Hungary deep-dive with year-over-year trends benchmarked against the EU-27 average.

</div>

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

---
id: chapter-hungary
layout: center
---

# Chapter 3 — Hungary

Hungary's yearly per-capita imports and exports across the four SITC energy categories (32, 33, 34, 35), benchmarked against the EU-27 per-capita average from 2021 to 2025.

---
id: hungary-32
layout: default
---

# Hungary — SITC 32 · Coal, coke and briquettes

Imports vs. exports, 2021–2025, with EU-27 average (per-capita)

<div class="h-80">
<Line :data="chartData" :options="chartOptions" />
</div>

<script setup>
import { Line } from 'vue-chartjs'
import { Chart as ChartJS, Title, Tooltip, Legend, LineElement, PointElement, CategoryScale, LinearScale } from 'chart.js'
ChartJS.register(Title, Tooltip, Legend, LineElement, PointElement, CategoryScale, LinearScale)
const chartData = {
  labels: [2021, 2022, 2023, 2024, 2025],
  datasets: [
    { label: 'HU imports',        data: [21.6, 33.9, 14.2, 7.1, 3.4],     borderColor: '#1f78b4', backgroundColor: '#1f78b4', tension: 0.2 },
    { label: 'HU exports',        data: [13.9, 7.5, 4.4, 5.4, 0.8],       borderColor: '#33a02c', backgroundColor: '#33a02c', tension: 0.2 },
    { label: 'EU-27 avg imports', data: [37.7, 104.5, 58.7, 39.5, 30.9],  borderColor: '#1f78b4', borderDash: [6,4], backgroundColor: 'transparent', tension: 0.2 },
    { label: 'EU-27 avg exports', data: [24.0, 51.2, 38.8, 32.2, 28.5],   borderColor: '#33a02c', borderDash: [6,4], backgroundColor: 'transparent', tension: 0.2 },
  ]
}
const chartOptions = {
  responsive: true, maintainAspectRatio: false,
  scales: { y: { title: { display: true, text: 'EUR per capita' } } }
}
</script>

- **Consistently below EU-27 average** — Hungary's per-capita coal imports (peak €33.9 in 2022) stayed well beneath the EU average (peak €104.5 in 2022), reflecting limited reliance on coal trade.
- **2022 energy-crisis spike, then sharp decline** — both HU imports and EU-27 averages peaked in 2022; HU imports then collapsed from €33.9 to €3.4 per capita by 2025, an 85% drop over three years.
- **Export activity near zero by 2025** — HU coal exports fell to €0.8 per capita, effectively phasing out coal trade on the export side.

---
id: hungary-33
layout: default
---

# Hungary — SITC 33 · Petroleum, petroleum products and related materials

Imports vs. exports, 2021–2025, with EU-27 average (per-capita)

<div class="h-80">
<Line :data="chartData" :options="chartOptions" />
</div>

<script setup>
import { Line } from 'vue-chartjs'
import { Chart as ChartJS, Title, Tooltip, Legend, LineElement, PointElement, CategoryScale, LinearScale } from 'chart.js'
ChartJS.register(Title, Tooltip, Legend, LineElement, PointElement, CategoryScale, LinearScale)
const chartData = {
  labels: [2021, 2022, 2023, 2024, 2025],
  datasets: [
    { label: 'HU imports',        data: [442, 607, 553, 514, 464],          borderColor: '#1f78b4', backgroundColor: '#1f78b4', tension: 0.2 },
    { label: 'HU exports',        data: [139, 198, 220, 228, 235],          borderColor: '#33a02c', backgroundColor: '#33a02c', tension: 0.2 },
    { label: 'EU-27 avg imports', data: [1119, 1858, 1495, 1484, 1302],     borderColor: '#1f78b4', borderDash: [6,4], backgroundColor: 'transparent', tension: 0.2 },
    { label: 'EU-27 avg exports', data: [625, 1032, 881, 836, 791],         borderColor: '#33a02c', borderDash: [6,4], backgroundColor: 'transparent', tension: 0.2 },
  ]
}
const chartOptions = {
  responsive: true, maintainAspectRatio: false,
  scales: { y: { title: { display: true, text: 'EUR per capita' } } }
}
</script>

- **Well below EU-27 benchmark on both sides** — HU per-capita petroleum imports (€442–€607) ran at roughly one-third of the EU-27 average (€1,119–€1,858); exports were even further behind.
- **2022 spike, then gradual normalization** — HU imports peaked in 2022 at €607 per capita alongside the EU-wide 2022 energy-crisis jump, then eased each year back to €464 by 2025.
- **Exports steadily rising** — unique among the SITC categories, HU petroleum exports grew every year from €139 (2021) to €235 (2025), narrowing the trade gap.

---
id: hungary-34
layout: default
---

# Hungary — SITC 34 · Gas, natural and manufactured

Imports vs. exports, 2021–2025, with EU-27 average (per-capita)

<div class="h-80">
<Line :data="chartData" :options="chartOptions" />
</div>

<script setup>
import { Line } from 'vue-chartjs'
import { Chart as ChartJS, Title, Tooltip, Legend, LineElement, PointElement, CategoryScale, LinearScale } from 'chart.js'
ChartJS.register(Title, Tooltip, Legend, LineElement, PointElement, CategoryScale, LinearScale)
const chartData = {
  labels: [2021, 2022, 2023, 2024, 2025],
  datasets: [
    { label: 'HU imports',        data: [397, 1172, 460, 369, 408],  borderColor: '#1f78b4', backgroundColor: '#1f78b4', tension: 0.2 },
    { label: 'HU exports',        data: [190, 322, 87, 83, 155],     borderColor: '#33a02c', backgroundColor: '#33a02c', tension: 0.2 },
    { label: 'EU-27 avg imports', data: [264, 882, 429, 276, 296],   borderColor: '#1f78b4', borderDash: [6,4], backgroundColor: 'transparent', tension: 0.2 },
    { label: 'EU-27 avg exports', data: [78, 329, 132, 87, 101],     borderColor: '#33a02c', borderDash: [6,4], backgroundColor: 'transparent', tension: 0.2 },
  ]
}
const chartOptions = {
  responsive: true, maintainAspectRatio: false,
  scales: { y: { title: { display: true, text: 'EUR per capita' } } }
}
</script>

- **Hungary above EU-27 average on gas imports** — the only SITC category where HU exceeds the benchmark; HU imports (€397–€1,172) sit above the EU-27 mean across every year from 2021 to 2025.
- **Dramatic 2022 spike** — HU gas imports nearly tripled from €397 (2021) to €1,172 (2022) during the Russia-Ukraine energy crisis, then collapsed to €460 in 2023 as prices and flows normalized.
- **Exports track EU pattern but below EU average from 2023 onward** — HU exports spiked in 2022 (€322), cratered in 2023–2024 (€83–€87), and partially recovered to €155 by 2025.

---
id: hungary-35
layout: default
---

# Hungary — SITC 35 · Electric current

Imports vs. exports, 2021–2025, with EU-27 average (per-capita)

<div class="h-80">
<Line :data="chartData" :options="chartOptions" />
</div>

<script setup>
import { Line } from 'vue-chartjs'
import { Chart as ChartJS, Title, Tooltip, Legend, LineElement, PointElement, CategoryScale, LinearScale } from 'chart.js'
ChartJS.register(Title, Tooltip, Legend, LineElement, PointElement, CategoryScale, LinearScale)
const chartData = {
  labels: [2021, 2022, 2023, 2024, 2025],
  datasets: [
    { label: 'HU imports',        data: [321, 738, 393, 359, 357],  borderColor: '#1f78b4', backgroundColor: '#1f78b4', tension: 0.2 },
    { label: 'HU exports',        data: [139, 328, 158, 186, 239],  borderColor: '#33a02c', backgroundColor: '#33a02c', tension: 0.2 },
    { label: 'EU-27 avg imports', data: [180, 380, 171, 157, 167],  borderColor: '#1f78b4', borderDash: [6,4], backgroundColor: 'transparent', tension: 0.2 },
    { label: 'EU-27 avg exports', data: [133, 299, 152, 136, 139],  borderColor: '#33a02c', borderDash: [6,4], backgroundColor: 'transparent', tension: 0.2 },
  ]
}
const chartOptions = {
  responsive: true, maintainAspectRatio: false,
  scales: { y: { title: { display: true, text: 'EUR per capita' } } }
}
</script>

- **Hungary runs hot on electricity vs. EU-27** — HU per-capita electricity imports run ~1.8–2.3x the EU-27 average across 2021–2025 (e.g. €357 vs €167 in 2025, a 2.14x ratio), consistent with Hungary being a net electricity importer.
- **2022 energy-crisis peak on both sides** — HU imports spiked to €738 per capita and exports to €328 in 2022, more than double their 2021 levels, mirroring the EU-wide surge.
- **Exports on an upward slope since 2023** — after a 2023 dip to €158, HU electricity exports rose to €186 (2024) and €239 (2025), narrowing (but not closing) the trade deficit.
