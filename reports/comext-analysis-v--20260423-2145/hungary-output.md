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
