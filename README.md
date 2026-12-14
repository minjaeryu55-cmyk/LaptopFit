# LaptopFit

A student laptop decision guide for **Group 5, GUI Design and Web Optimization, Week 8 — Testable Prototype**, University of Europe for Applied Sciences.

Live website: https://minjaeryu55-cmyk.github.io/LaptopFit/

## Project

`index.html` contains the complete website: responsive CSS, inline SVG illustrations, the six-question questionnaire, and JavaScript recommendation rules. The only other files are two self-hosted fonts in `fonts/` (Geist and Bricolage Grotesque, SIL Open Font License, licence texts alongside). There are no dependencies, third-party requests, backend, database, ads, or tracking.

The look is a dark glass style: translucent panels over three soft pools of light, with one colour spectrum (the keyboard light of a gaming laptop) marking progress and the selected answer. Motion is limited to short transitions and is switched off for visitors who prefer reduced motion.

The questionnaire compares MacBooks and Windows gaming laptops using software requirements, gaming compatibility, daily routine, budget, and priorities. It flags conflicting requirements, CUDA needs, operating-system restrictions, and unconfirmed compatibility. Results are guidance, not a guarantee or a specific model recommendation; prices are not checked live.

Answers are held only in page memory and are cleared on refresh or by **Start over**. **Edit my answers** and **Back** retain selections during the current visit.

## Run locally

Open `index.html` in a browser, or run:

```sh
python -m http.server 4173
```

Then visit http://localhost:4173/. JavaScript must be enabled.

## Deployment

GitHub Pages serves the `main` branch from `/` (the repository root). `.nojekyll` keeps deployment static; no build step or paid hosting is required. Push changes to `main` to redeploy.
