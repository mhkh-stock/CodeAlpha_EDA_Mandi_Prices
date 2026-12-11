# CodeAlpha — Exploratory Data Analysis: Pakistan Mandi Prices

**CodeAlpha Data Analytics Internship, Task 2: Exploratory Data Analysis**
Muhammad Hashir (Student ID: CA/DF1/457192)

## What this is
I collect mandi (wholesale market) prices every day for my own Mandi Price
Intelligence project. The prices come from AMIS Pakistan (amis.pk), the
official daily wholesale rate list. This notebook explores one day of that
data: **11 December 2026** — 1,009 crop-city rows, 70 cities, 84 crops.

## Files
- `eda.ipynb` — the analysis notebook (cleaning, summary stats, cheapest vs
  most expensive cities, outlier check, findings)
- `mandi_prices_2026-12-11.csv` — the data snapshot used, with source and
  collection date inside

## Headline findings
- Onion averages Rs 8,387 per 100 kg across 40 cities, but ranges from
  Rs 4,750 (RajanPur) to Rs 9,800 (Sraialamgir) — more than 2x on the same day.
- Tomato averages Rs 6,777 per 100 kg across 55 cities (Rs 5,250 Lodhran to
  Rs 7,750 Bhalwal). Potato (fresh) averages Rs 4,819 per 100 kg.
- The official list contains typing errors (e.g. guava Rs 190 → Rs 18,700 in
  one day). The notebook flags them instead of hiding them.
- 549 prices rose since yesterday and 460 fell — no single market direction.

## Run it
Open `eda.ipynb` in Jupyter or Google Colab and run all cells. It only
needs pandas. The CSV must sit next to the notebook.

Data source: AMIS Pakistan (amis.pk), collected 11 December 2026.
