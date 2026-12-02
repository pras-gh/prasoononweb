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

## Editing content

Everything lives in the `CONTENT` block at the top of the `<script>` in `index.html`:

- `CHAPTERS` — the five habitats (Problem → Bet → Shipped → Key species)
- `STORY` / `CONNECT` — Storymode order and the lines between habitats
- `LOG` — Field log entries (add an object to add an entry; tags: Evals, RAG, Cost, Experiments)
- `KIT` — toolkit backpack items
- `LINKEDIN_URL` — **placeholder, replace before launch**

## Photos

Put `evident.jpg` and `trail.jpg` next to `index.html`. Until they exist, the
chapter shows a striped placeholder frame.
