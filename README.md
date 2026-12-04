# prasoononweb — Mission: Product

A single-page, game-style portfolio for Prasoon Pathak. The whole site is one
file, `index.html`: plain HTML/CSS/JS, no build step.

## Run locally

```bash
python3 -m http.server 3200
```

Then open http://127.0.0.1:3200.

## Deploy

Drop the folder on Netlify or Vercel as a static site (no build command,
publish directory = repo root).

## Domain

The site lives at https://prasoon.space. The canonical URL, the Open Graph
tags, `robots.txt` and `sitemap.xml` all point there.

`og.png` is the 1200×630 link preview: a render of the start screen. After
changing the start screen, regenerate it with the local server running:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --hide-scrollbars --force-device-scale-factor=1 --window-size=1200,630 --virtual-time-budget=8000 --screenshot=og.png http://127.0.0.1:3200/
```

## Editing content

Everything lives in the `CONTENT` block at the top of the `<script>` in `index.html`:

- `CHAPTERS` — the five habitats (Problem → Bet → Shipped → Key species)
- `STORY` / `CONNECT` — Storymode order and the lines between habitats
- `LOG` — Field log entries (add an object to add an entry; tags: Evals, RAG, Cost, Experiments)
- `KIT` — toolkit backpack items
- `LINKEDIN_URL` — LinkedIn link on the hire screen

## Photos

A chapter shows a photo in its "Shipped" step when its `CHAPTERS` entry has a
`photo:{src, caption}` line. Today only Evident has one (`evident.jpg`, next to
`index.html`). If a listed file is missing, the chapter shows a striped
placeholder frame; a chapter with no `photo` line shows no photo at all.
