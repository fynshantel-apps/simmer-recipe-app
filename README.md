# Simmer — Anti-Bloat Recipe Extractor & Kitchen Companion

Simmer turns cluttered recipe content into clean, easy-to-follow cooking experiences. Paste a recipe, extract its ingredients and steps, scale servings, manage grocery lists, run kitchen timers, and save favourites in a personal cookbook.

**Less scrolling. Less clutter. More cooking.**

## Features
- Recipe text cleanup with ingredient and instruction extraction
- Serving scaler with fraction-aware quantities
- Ingredient checklist and grocery list with aisle grouping
- Multiple cooking timers with pause, reset and audio alerts
- Step-by-step cooking and hands-free Kitchen Mode
- Searchable saved recipe collection
- Local browser persistence
- Responsive desktop and mobile navigation
- Installable PWA manifest

## Getting started
```bash
npm install
npm run dev
```

Create a production build with `npm run build`.

## Notes
Recipe text extraction runs locally in the browser. Direct URL extraction is presented as a future server-side integration because many recipe websites block browser cross-origin requests (CORS). No account or backend is required for the current local-first experience.

## Stack
React 19 · Vite · Tailwind CSS v4 · lucide-react