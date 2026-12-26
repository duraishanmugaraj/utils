# AGENTS.md

Instructions for coding agents working in this repo.

## What this repo is

A set of small browser tools published at https://duraishanmugaraj.github.io/utils/. Each tool is one self-contained `index.html` in its own folder. There is no build step and no package manager. `.github/workflows/static.yml` deploys the whole repo to GitHub Pages on every push to `main`.

## Designing HTML pages

Before you design or restyle any HTML page here, read and follow the frontend-design skill:

https://github.com/anthropics/claude-plugins-official/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md

If you can't fetch it, stop and ask the user rather than designing without it. Each tool should keep its own visual identity, and the landing page should show each tool in that tool's colours.

## Adding a new util

A new tool is not done until every item below is finished. The README and the About section are the steps most often missed, so do them in the same change.

1. Create `<tool-name>/index.html` as a single file. Use relative links so it works under `/utils/<tool-name>/`.
2. Add a panel for it to `index.html`, the landing page, in the tool's own colours, linking to `<tool-name>/`.
3. **Update `README.md`.** Add a row to the tools table with the live link (`https://duraishanmugaraj.github.io/utils/<tool-name>/`) and a one-line description. Add the folder to the layout block.
4. **Update the GitHub About section.** Make the description name every tool, keep the homepage set to the live site, and add relevant topics:

   ```sh
   gh repo edit duraishanmugaraj/utils \
     --description "Small single-file browser tools: <list every tool>." \
     --homepage "https://duraishanmugaraj.github.io/utils/" \
     --add-topic <topic>
   ```

   If `gh` points at another host, use the REST API with a token instead: `PATCH https://api.github.com/repos/duraishanmugaraj/utils` with `description` and `homepage`, and `PUT .../topics` with `names`.
5. Consider adding the tool to `.github/assets/banner.svg`. It is hand-written SVG with CSS animation and system fonts only, because GitHub serves README images without web fonts or scripts. Keep `prefers-reduced-motion` support.
6. Test the page locally (for example `python3 -m http.server`) at desktop and 390px mobile widths. Check the console for errors.
7. After pushing, confirm the "Deploy static content to Pages" run succeeded and the new URL returns 200.

## Conventions

- Plain HTML, CSS and JavaScript only. Load fonts from Google Fonts if needed; avoid other runtime dependencies.
- Don't add a second Pages workflow. An earlier `pages.yml` deployed only one tool as the site root and hid the landing page.
- Never commit tokens or credentials.
