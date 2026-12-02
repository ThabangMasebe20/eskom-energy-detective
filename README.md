# ⚡ The Energy Detective: Breakdowns vs the Green Build-Out

> **Running to Stand Still: Eskom lost nearly 4 MW of coal for every 1 MW of green energy built.**

*Data Science entry for the NOA Graduate Technology Analyst AI Creative Challenge 2027*

![Headline visual: Eskom capacity lost to breakdowns vs renewable capacity built, 2018 to 2022](headline_visual.png)

## 🎙️ The 30-Second Explainer

South Africa is building wind and solar, so why do the lights still go out? I dug into more than four years of hourly Eskom data and found that for every 1 MW of green capacity we built, we lost nearly 4 MW of coal to breakdowns. Worse, load-shedding hits hardest around sunset, as solar output fades to almost nothing. The pattern shows that building daytime solar might not be enough. We need clean energy that works at night, like wind and storage, and we need it to outrun the collapsing coal fleet.

## 📖 About the Project

I used Eskom's hourly station build-up data (`ESK2033.csv`, **37,704 hours of actuals from 1 Apr 2018 to 19 Jul 2022**) to look for the story hidden in it: a race between **breakdowns** at Eskom's power stations and the **renewable energy** being built, and *when* in the day the shortfall hurts most.

## 🔍 Key Findings

**1. Breakdowns outran the green build-out.** Same winter window (1 Apr to 19 Jul) in both years, so seasonality can't fake the result:

| | 2018 | 2022 | Change |
|---|---|---|---|
| Capacity lost to breakdowns | 6,514 MW | 14,227 MW | **+7,714 MW** |
| Renewable capacity built | 3,874 MW | 5,954 MW | **+2,080 MW** |

That is about **3.7 MW lost for every 1 MW built**. Measured against what renewables actually *delivered*, breakdowns grew **13x faster**.

**2. The pain lands in the evening.** Between 17:00 and 21:59, a window of just 5 hours, sits **33% of all load-shed energy**. Load shedding is most likely from 17:00 to 19:00 (about 14% of hours), while solar falls from about 307 MW to about 2 MW. Solar only reaches zero at 20:00.

## 🚨 One Honest Check

My first load of `ESK2033.csv` looked fine at a glance, but the dates had silently become the index and every column label sat one place off. Rather than trust it, I counted the fields in every row myself: the header has 42 names, but 37,654 rows have 43 values. The extra, unlabelled field sits on the right-hand side of the file, so I only kept the 38 columns I could prove were aligned. The proof: renewables add up to the total and demand minus renewables equals residual demand (to within 0.001 MW), pumped storage returns 75.2% of what it pumps (typical for pumped hydro), and the biggest load-shedding hour is 9 Dec 2019 at 19:00.

## 🛠️ How I Did It

1. **Load and inspect** the data and fix the hidden column shift
2. **Clean** it: parse dates, check for gaps and duplicates, drop the 6,120 forecast-only hours
3. **Sense-check** it: test the numbers against things that must be true
4. **Follow the clue:** breakdowns vs renewables
5. **Find where it hurts:** load shedding by hour of day
6. **Reflect** on how I worked with AI (last section of the notebook)

## 📝 Notes on the Data

- `Total UCLF` (unplanned breakdowns) covers Eskom's whole fleet, not only coal. Thermal (coal) plants supply about 88% of the power the grid needs, so "coal" is used as shorthand.
- Renewables here are utility-scale only. Rooftop solar doesn't appear in the file.
- The file runs to 31 Mar 2023, but actuals stop on 19 Jul 2022. The last 6,120 hours contain forecasts only and are excluded.

## 🚀 How to Run

```bash
pip install pandas matplotlib jupyter
jupyter notebook energy_detective.ipynb
```


## 📂 Files

| File | What it is |
|---|---|
| `energy_detective.ipynb` | The full analysis, with the AI journey in the last section |
| `headline_visual.png` | The headline chart |
| `README.md` | This file |
| `ESK2033.csv` | This dataset |

## 👤 Author

**Thabang Masebe** · [GitHub](https://github.com/ThabangMasebe20)
