# vivDesign — Design Contract

This is the design system the build reads. It is descriptive of the current site, not a wishlist.

## Brand idea

A reference catalog you can play with. Dark field, editorial serif display type, mono metadata, one warm accent family. Every card is a direct link to a component; every interactive entry is a single dependency-free HTML file.

## Tokens

```css
--bg-dark: #0a0a0f;
--surface: #14141f;
--surface-elevated: #1e1e2e;
--border: #2a2a3a;
--text-primary: #f0f0f5;
--text-secondary: #8888a0;
--accent: #ff6b35;
--accent-secondary: #00d4aa;
--accent-mixed: #a855f7;
```

- Display: `Playfair Display`, serif — editorial headlines; italic is reserved for the gradient phrase in the hero ("A playground.").
- Body: `DM Sans`, sans-serif — descriptions and controls.
- Metadata: `JetBrains Mono`, monospace — counts, kinds, categories, tags.
- Accent discipline: orange is the primary signal, mint is the secondary/status signal, purple is used for mixed/gradient accents. Do not introduce a fourth accent family.
- Surfaces use 16px card radius; previews use the existing thumbnail frame. Do not flatten the catalog into a different visual language.

## Catalog contract

- Six sections: Styles 38 · Styles DB 150 · Visual Add-ons 25 · Interactive 130 · Techniques 226 · Top 200 200. Total 769 components.
- Interactive has six families: Generative Art 36, Pointer & Physics 24, 3D & Depth 23, Type & Image 20, Play & Reveal 22, Agentic UX 5.
- Every card has a stable hash route `#/<section>/<id>` and a **Copy link** control.
- Every interactive entry has: a thumbnail, a number + family label, a title, a one-line description, tags, and a detail page with a live demo iframe.
- Agentic UX is the control-room family: Motion Personality Lab, Frame Scrubber, Proof Gate, Contract Tabs, Live Storyboard. It must read as verification and direction, not another art toy.

## Responsive rules

- Interactive grid: 4 columns above 1180px, 3 columns at 1180–901, 2 columns at 900–621, 1 column at 620 and below. Agentic UX uses 5 columns above 1180px so the five-card family fits one row.
- Top navigation may scroll horizontally on narrow screens; it must not create page-level horizontal overflow.
- Thumbnails for the first cards and the entire Agentic UX family load eagerly. Agentic thumbnails decode synchronously so full-page and mobile captures never show empty previews.

## Motion and accessibility

- Playgrounds pause off-screen, cap DPR, include keyboard/touch paths, and render a still under `prefers-reduced-motion`.
- Interactive targets stay at or above 44px where touch matters.
- Text contrast is measured against its real background. Body copy is never left to ambient gradient contrast.
- Cards keep a visible focus state and an accessible name; decorative art is `aria-hidden`.

## Proof contract

Run before calling a change shipped:

```bash
npm run build
./scripts/verify.sh
python3 scripts/build_catalog.py
```

`verify.sh` must prove the app boots, the Agentic UX filter renders five cards, a detail route opens with its live iframe, and no console errors or page overflow appear. Screenshots land in `.verify/artifacts/`.

## Current status

- `master` is the active branch; the Agentic UX family is merged and rebased cleanly.
- `public/catalog.json` is generated from source data and must match the six section counts above.
