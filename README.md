# GPT-5.3 Codex Cinematic Showcase

A cinematic, single-page website presenting GPT-5.3 Codex as a frontier agentic collaborator, with official evaluation highlights and role-based use cases.

## Overview

This project is a static HTML/CSS site designed for fast loading and easy hosting.

It includes:
- A neo-noir visual style (dark gradients, glow accents, cinematic motion)
- Official GPT-5.3-Codex benchmark snapshot table
- Role-based use cases (Engineering, Product, Design/Frontend, Data/Analytics)
- Workflow section for practical collaboration (Frame -> Execute -> Verify -> Deliver)
- Source links and benchmark timestamp notes

## Features

- Cinematic hero with animated stat counters
- Semantic benchmark comparison table with mobile horizontal scroll support
- Staggered reveal animations using Intersection Observer
- Subtle parallax spotlight effects
- Reduced motion support via `prefers-reduced-motion`
- Keyboard-visible focus states for accessibility
- No framework, no bundler, no API dependencies

## Tech Stack

- `index.html`
- `styles.css`
- Minimal inline JavaScript (for reveal/counter/parallax behavior)
- Google Fonts (`Sora`, `IBM Plex Mono`)

## Project Structure

```text
.
|- index.html
|- styles.css
|- README.md
```

## Run Locally

### Option 1: Open directly
Open `index.html` in your browser.

### Option 2: Local server (recommended)

```powershell
cd "c:\Users\MD ATHAR\Desktop\gpt5.3-codex"
python -m http.server 5173
```

Then open:

`http://localhost:5173`

Stop with `Ctrl + C`.

## Deploy

You can host this on any static host:
- GitHub Pages
- Netlify
- Vercel (static)
- Cloudflare Pages

Since this is a static site, deployment is just publishing `index.html` and `styles.css`.

## Content Notes

The evaluations shown in the website were entered from official OpenAI pages and presented as a snapshot.

Primary sources referenced in the site:
- https://openai.com/index/introducing-gpt-5-3-codex/
- https://openai.com/index/introducing-upgrades-to-codex/
- https://openai.com/index/introducing-codex/

## Accessibility and UX

- Focus outlines are enabled for keyboard navigation
- Table container is focusable for easier keyboard scrolling on small screens
- Motion is reduced automatically when user system preferences request reduced motion

## Customization

To customize quickly:
- Update copy/content in `index.html`
- Adjust theme variables in `styles.css` under `:root`
- Tweak motion intensity in the script and keyframes

## License

No license file is currently defined in this repository.
