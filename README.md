# LaptopFit

A student laptop decision guide for **Group 5, GUI Design and Web Optimization, Week 8 — Testable Prototype**, University of Europe for Applied Sciences.

Live website: https://minjaeryu55-cmyk.github.io/LaptopFit/

## Project

`index.html` contains the complete website: responsive CSS, inline SVG illustrations, a questionnaire of up to twelve questions, and JavaScript recommendation rules. The only other files are two self-hosted fonts in `fonts/` (Geist and Bricolage Grotesque, SIL Open Font License, licence texts alongside). There are no dependencies, third-party requests, backend, database, ads, or tracking.

The look is a dark glass style: translucent panels over soft pools of light, with one colour spectrum (the keyboard light of a gaming laptop) marking progress and the selected answer. The landing page shows the laptop types in a draggable WebGL card carousel, with previous and next buttons, a text list for screen readers, and a static illustration where WebGL is not available. Motion is switched off for visitors who prefer reduced motion.

Version 2 recommends one of 14 laptop types, from a Chromebook and a budget Windows laptop to MacBook Neo, Air and Pro, four kinds of gaming laptop and a creator laptop. It uses software requirements, gaming needs, daily routine, screen size, workload, storage, how long the laptop should last, preferred system, budget and priorities. Each result names a memory, storage and graphics configuration, an estimated price with a label for how it fits the budget, two alternatives, and links to compare current prices. It flags conflicting requirements, CUDA needs, operating-system restrictions, and unconfirmed compatibility. Results are guidance, not a guarantee; the prices are rough estimates from December 2026 and are not checked live.

Answers are kept in the browser tab (`sessionStorage`), so they survive a reload and the browser Back button moves between questions. **Start over** clears them. Every answer on the result page has a **Change** button that returns straight to the result.

## Run locally

Open `index.html` in a browser, or run:

```sh
python -m http.server 4173
```

Then visit http://localhost:4173/. JavaScript must be enabled.

## Deployment

GitHub Pages serves the `main` branch from `/` (the repository root). `.nojekyll` keeps deployment static; no build step or paid hosting is required. Push changes to `main` to redeploy.
