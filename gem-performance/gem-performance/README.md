# GEM Performance Website

**Disseminating sport science into performance gems — tools and research summaries to support peak performance.**
By G.E.McConnochie PhD

---

## Quick Start

### Requirements
- [Node.js](https://nodejs.org) version 18 or higher

### Run locally
```bash
npm install
npm run dev
```
Then open http://localhost:4321 in your browser.

### Build for production
```bash
npm run build
```

---

## Deploy to Netlify

### Option 1 — Netlify CLI (recommended)
```bash
npm install
npm run build
npx netlify deploy --prod --dir=dist
```

### Option 2 — Connect GitHub
1. Push this folder to a GitHub repository
2. Go to app.netlify.com → Add new site → Import from GitHub
3. Build command: `npm run build`
4. Publish directory: `dist`
5. Deploy

### Option 3 — Drag & Drop
Run `npm run build` locally, then drag the `dist` folder to netlify.com/drop

---

## Project Structure

```
gem-performance/
├── public/
│   ├── logo.png                         # Your logo
│   └── tools/
│       └── sweat-rate-calculator.html   # Standalone calculator
├── src/
│   ├── layouts/
│   │   └── Layout.astro                 # Main layout (nav, footer)
│   └── pages/
│       ├── index.astro                  # Home page
│       ├── 404.astro                    # Not found page
│       ├── about/
│       │   └── index.astro              # About page
│       ├── blog/
│       │   ├── index.astro              # Blog listing
│       │   └── hydration-sodium-guide.astro  # Sample post
│       └── calculators/
│           ├── index.astro              # Calculators listing
│           └── sweat-rate.astro         # Sweat rate calculator page
├── astro.config.mjs
├── netlify.toml
└── package.json
```

---

## Adding a New Blog Post

1. Create a new file in `src/pages/blog/` e.g. `my-new-post.astro`
2. Copy the structure from `hydration-sodium-guide.astro`
3. Update the title, content, and metadata
4. Add it to the posts array in `src/pages/blog/index.astro`

## Adding a New Calculator

1. Build the calculator as a standalone HTML file
2. Drop it in `public/tools/`
3. Create a new page in `src/pages/calculators/` following the `sweat-rate.astro` pattern
4. Add it to the tools array in `src/pages/calculators/index.astro`

---

## Customisation

- **Colours**: Edit CSS variables in `src/layouts/Layout.astro` under `:root`
- **Fonts**: Change the Google Fonts import in `Layout.astro`
- **Site URL**: Update `site` in `astro.config.mjs` when you have your domain
