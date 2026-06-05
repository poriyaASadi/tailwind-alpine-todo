# FlowTask — Tailwind + Alpine.js Todo List

A polished, zero-build todo list app built with **Tailwind CSS** and **Alpine.js**, featuring an **animated blue sidebar** (flowing gradient, floating glow orbs, shimmer nav items, and a live progress card).

## Features

- Animated blue gradient sidebar with floating glow orbs and shimmer hover effects
- Collapsible sidebar (icon-only rail when collapsed)
- Add / complete / delete tasks
- Filter by **All / Active / Completed** with live counts
- Live progress bar showing completion percentage
- "Clear completed" action
- Persists to `localStorage` — your tasks survive refreshes
- Fully responsive, no build step required

## Tech

- [Tailwind CSS](https://tailwindcss.com/) via CDN (Play CDN)
- [Alpine.js](https://alpinejs.dev/) v3 via CDN
- Plain `index.html` — no bundler, no install

## Run locally

It's a single static file. Open it directly, or serve it:

```bash
# Option 1: open directly
open index.html        # macOS
xdg-open index.html    # Linux

# Option 2: simple static server
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Project structure

```
.
├── index.html   # the entire app (markup, styles, Alpine component)
└── README.md
```

## Notes

The Tailwind Play CDN is intended for development/prototyping. For production you'd typically install Tailwind via npm and build a purged stylesheet, but for this demo the CDN keeps it dependency-free.
