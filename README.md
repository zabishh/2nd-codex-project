# GPT-5.3 Codex Cinematic Showcase

A cinematic multi-page website presenting GPT-5.3 Codex with official evaluation evidence, role-based use cases, and a source-verified narrative.

## Overview

This project is a static HTML/CSS experience designed for fast loading and GitHub Pages style hosting.

Highlights:
- Neo-noir visual direction with subtle animated artifacts
- Official GPT-5.3-Codex benchmark snapshot
- Role-based scenario pages for practical team usage
- Smart redirects from legacy hash links to dedicated pages

## Page Map

- `index.html` (Home + Workflow)
- `evals.html` (Benchmark comparison and key takeaways)
- `use-cases.html` (Role-based scenarios)
- `sources.html` (Official references + attributions)

## Features

- Cinematic hero layouts with local SVG imagery
- Visual artifact layers (`grid`, `scanlines`, `HUD`, `signal-wave`)
- Redirect contract on Home:
- `index.html#evals` -> `./evals.html`
- `index.html#use-cases` -> `./use-cases.html`
- `index.html#sources` -> `./sources.html`
- `index.html#workflow` stays on Home
- Accessible focus states and reduced-motion behavior
- No framework and no external runtime JavaScript dependencies

## Tech Stack

- `index.html`, `evals.html`, `use-cases.html`, `sources.html`
- `styles.css`
- Minimal inline JavaScript for reveal/counter/parallax and redirects
- Google Fonts: `Sora`, `IBM Plex Mono`

## Project Structure

```text
.
|- index.html
|- evals.html
|- use-cases.html
|- sources.html
|- styles.css
|- README.md
|- assets/
   |- images/
      |- hero-lab.svg
      |- evals-console.svg
      |- use-engineer.svg
      |- use-product.svg
      |- use-design-data.svg
   |- artifacts/
      |- grid.svg
      |- scanlines.svg
      |- hud-corners.svg
      |- signal-wave.svg
```

## Content Notes

Benchmark values are presented as a snapshot (As of February 5, 2026) and sourced from official OpenAI pages:
- https://openai.com/index/introducing-gpt-5-3-codex/
- https://openai.com/index/introducing-upgrades-to-codex/
- https://openai.com/index/introducing-codex/

## Asset Attribution

Image assets in `assets/images/` are custom OpenAI-adjacent project-generated SVG files:
- `hero-lab.svg`
- `evals-console.svg`
- `use-engineer.svg`
- `use-product.svg`
- `use-design-data.svg`

These visuals are original project assets and are not official OpenAI artwork.

Artifact files in `assets/artifacts/` are also custom project-generated SVG assets.

## Accessibility and UX

- Visible keyboard focus styles
- Focusable benchmark table wrapper for keyboard scrolling on smaller screens
- `prefers-reduced-motion` handling for animations/parallax

## License

No license file is currently defined in this repository.
