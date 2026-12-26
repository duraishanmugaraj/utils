<a href="https://duraishanmugaraj.github.io/utils/">
  <img src=".github/assets/banner.svg" alt="utils: a car EMI calculator and a colour palette picker" width="100%">
</a>

# utils

Small browser tools, each a single HTML page with no build step. Live at **https://duraishanmugaraj.github.io/utils/**

| Tool | What it does |
| --- | --- |
| [Car EMI calculator](https://duraishanmugaraj.github.io/utils/car-emi-calculator/) | Turns an on-road quote into monthly EMIs for one to five years. |
| [Palette picker](https://duraishanmugaraj.github.io/utils/palette-picker/) | Compares 27 dark and light colour palettes, shortlists favourites and copies a ready prompt for a coding agent. |

## Layout

```text
index.html                    landing page linking every tool
car-emi-calculator/           one folder per tool, each with its own index.html
palette-picker/
.github/assets/banner.svg     the banner above
.github/workflows/static.yml  deploys the whole repo to GitHub Pages on push to main
```

Adding a tool? Follow [AGENTS.md](AGENTS.md).
