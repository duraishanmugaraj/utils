<a href="https://duraishanmugaraj.github.io/utils/">
  <img src=".github/assets/banner.svg" alt="utils: a car EMI calculator, a colour palette picker, a Chennai home loan calculator, savings calculators, a budget planner and a Walmart shares to rupees converter" width="100%">
</a>

# utils

Small browser tools, each a single HTML page with no build step. Live at **https://duraishanmugaraj.github.io/utils/**

| Tool | What it does |
| --- | --- |
| [Car EMI calculator](https://duraishanmugaraj.github.io/utils/car-emi-calculator/) | Turns an on-road quote into monthly EMIs for one to five years. |
| [Home loan calculator](https://duraishanmugaraj.github.io/utils/home-loan-emi-calculator/) | Breaks down a Chennai house purchase: loan, registration duties, GST, MODT, upfront cash and EMIs from 5 to 20 years. |
| [Savings calculators](https://duraishanmugaraj.github.io/utils/investment-calculator/) | SIP, goal (reverse SIP), lumpsum, SWP, FD, RD and FIRE calculators with sliders, charts, year-by-year tables and an optional yearly step-up. Works in Indian tax for 2026-27: equity STCG and LTCG, debt funds and FD/RD interest at your slab. |
| [Budget planner](https://duraishanmugaraj.github.io/utils/budget-planner/) | Splits your monthly income into rent, expenses, travel and investments. Fill each line in rupees or as a percentage, the other fills itself, and every line totals up for the year. |
| [Walmart shares in rupees](https://duraishanmugaraj.github.io/utils/walmart-stock-inr/) | Type how many WMT shares you hold and see their worth in rupees at the live Nasdaq price and USD to INR rate, after a 2.50% conversion fee, with the day's change and the after-hours price. Uses CNBC's public quote feed, so no API key. |
| [Palette picker](https://duraishanmugaraj.github.io/utils/palette-picker/) | Compares 27 dark and light colour palettes, shortlists favourites and copies a ready prompt for a coding agent. |

## Layout

```text
index.html                    landing page linking every tool
car-emi-calculator/           one folder per tool, each with its own index.html
home-loan-emi-calculator/
investment-calculator/
budget-planner/
walmart-stock-inr/
palette-picker/
.github/assets/banner.svg     the banner above
.github/workflows/static.yml  deploys the whole repo to GitHub Pages on push to main
```

Adding a tool? Follow [AGENTS.md](AGENTS.md).
