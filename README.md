# ⚡ Eskom Breakdowns vs the Green Build-Out 🐍

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-2EA44F?style=for-the-badge)

> **Running to Stand Still: Eskom lost nearly 4 MW of coal for every 1 MW of green energy built.**

*A real-world data sciences & analysis case study on South Africa's electricity grid.*

![Eskom capacity lost to breakdowns vs renewable capacity built, 2018 to 2022](headline_visual.png)

## 🎙️ In a Nutshell

South Africa is building wind and solar, so why do the lights still go out? I dug into more than four years of hourly Eskom data and found that for every 1 MW of green capacity we built, we lost nearly 4 MW of coal to breakdowns. Worse, load-shedding hits hardest around sunset, as solar output fades to almost nothing. The pattern shows that building daytime solar might not be enough. We need clean energy that works at night, like wind and storage, and we need it to outrun the collapsing coal fleet.

## 📖 Project Overview

This project analyses Eskom's hourly station build-up data to answer one question: **is the renewable build-out keeping pace with the breakdowns in the existing fleet, and when does the shortfall hurt most?**

| | |
|---|---|
| 🗓️ **Period** | 1 Apr 2018 to 19 Jul 2022 |
| ⏱️ **Data** | 37,704 hourly records of actuals |
| 🎯 **Focus** | Capacity lost to breakdowns, renewable capacity built, load shedding by hour of day |
| 🧰 **Tools** | Python, pandas, Matplotlib, Jupyter |

## 🔍 Key Findings

**1. 📉 Breakdowns outran the green build-out.** The same winter window (1 Apr to 19 Jul) is compared in both years, so seasonality can't distort the result:

| | 2018 | 2022 | Change |
|---|---|---|---|
| Capacity lost to breakdowns (average) | 6,514 MW | 14,227 MW | **+7,714 MW** |
| Renewable capacity built (average) | 3,874 MW | 5,954 MW | **+2,080 MW** |

That is about **3.7 MW lost for every 1 MW built**. Measured against what renewables actually *delivered* (+573 MW), breakdowns grew **13x faster**.

**2. 🌇 The pain lands in the evening.** The window from 17:00 to 21:59 is just 5 hours of the day, yet it holds **33% of all load-shed energy**. Load shedding is most likely from 17:00 to 19:00 (about 14% of hours), while solar falls from about 307 MW to about 2 MW. Solar only reaches zero at 20:00, and wind keeps delivering about 1,000 MW.

## 💡 What It Means

Daytime solar is necessary but not enough. New clean supply has to outrun a fleet that breaks down more each year, and it has to be available in the evening: wind, storage and solar paired with storage.

## 🧪 Data Quality Check

My first load of `ESK2033.csv` looked fine at a glance, but the dates had silently become the index and every column label sat one place off. Rather than trust it, I counted the fields in every row myself: the header has 42 names, but 37,654 rows have 43 values. The extra, unlabelled field sits on the right-hand side of the file, so I only kept the 38 columns I could prove were aligned. The proof: renewables add up to the total, demand minus renewables equals residual demand (to within 0.001 MW), and pumped storage returns 75.2% of what it pumps (typical for pumped hydro).

## 🛠️ Approach

1. 📥 **Load and inspect** the data and fix the hidden column shift
2. 🧹 **Clean** it: parse dates, check for gaps and duplicates, drop the 6,120 forecast-only hours
3. ✅ **Sense-check** it: test the numbers against things that must be true
4. 🔎 **Follow the clue:** breakdowns vs renewables, over the same window in both years
5. 🕔 **Find where it hurts:** load shedding by hour of day

## 📝 Notes on the Data

- `Total UCLF` (unplanned breakdowns) covers Eskom's whole fleet, not only coal. Thermal (coal) plants supply about 88% of the power the grid needs, so "coal" is used as shorthand.
- Renewables here are utility-scale only. Rooftop solar doesn't appear in the file.
- The file runs to 31 Mar 2023, but actuals stop on 19 Jul 2022. The last 6,120 hours contain forecasts only and are excluded.
- All figures are **averages across the hours of each window**, measured in capacity (MW), not energy (MWh).

## 🚀 How to Run

```bash
git clone https://github.com/ThabangMasebe20/eskom-energy-detective.git
cd eskom-energy-detective
pip install pandas matplotlib jupyter
jupyter notebook main.ipynb
```

## 📂 Project Structure

```
eskom-energy-detective/
├── energy_detective.ipynb            # Full analysis: load, clean, check, analyse, visualise
├── headline_visual.png   # Headline chart
├── ESK2033.csv           # Raw dataset
└── README.md             # This file
```

## 👤 Author

**Thabang Masebe** 🐍 · [GitHub](https://github.com/ThabangMasebe20)
