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
