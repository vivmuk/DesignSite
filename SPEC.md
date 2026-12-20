# Design Styles Dashboard

A comprehensive visual reference for 30+ design styles with example website templates.

## Project Overview

- **Type**: React Dashboard Application
- **Core Functionality**: Interactive tabbed dashboard showcasing 30 design styles with visual previews and example website mockups
- **Target Users**: Designers, developers, creative professionals

## UI/UX Specification

### Layout Structure

- **Header**: Fixed top bar with title and style selector
- **Main Content**: Full-width style showcase with split view (info panel + visual preview)
- **Tab Navigation**: Left sidebar with all 30 styles + mixed combinations section
- **Responsive**: Desktop-first (1200px+), tablet (768px), mobile (480px)

### Visual Design

**Color Palette (Dashboard Chrome)**
- Background: `#0a0a0f` (deep noir)
- Surface: `#14141f` (card backgrounds)
- Surface Elevated: `#1e1e2e` (hover states)
- Border: `#2a2a3a` (subtle dividers)
- Text Primary: `#f0f0f5` (headings)
- Text Secondary: `#8888a0` (body)
- Accent: `#ff6b35` (orange accent for active states)
- Accent Secondary: `#00d4aa` (teal for mixed styles)

**Typography**
- Dashboard Title: "Playfair Display", serif, 32px, weight 700
- Tab Labels: "JetBrains Mono", monospace, 13px, weight 500
- Style Title: "Playfair Display", serif, 28px
- Body Text: "DM Sans", sans-serif, 15px
- Code/Labels: "JetBrains Mono", monospace, 12px

**Spacing**
- Sidebar width: 280px
- Content padding: 48px
- Card gap: 24px
- Section spacing: 32px

**Visual Effects**
- Tab hover: scale(1.02) with 200ms ease
- Active tab: left border accent + background shift
- Card transitions: 300ms cubic-bezier(0.4, 0, 0.2, 1)
- Preview area: subtle grain texture overlay

### Components

1. **Sidebar Navigation**
   - Collapsible category headers
   - Individual style items with icon indicators
   - Active state indicator (accent bar left)
   - Scroll to highlighted section

2. **Style Preview Card**
   - Style name with number badge
   - Description paragraph
   - Color palette swatches (5 colors)
   - Typography recommendations
   - Key characteristics tags

3. **Website Mockup Preview**
   - Browser chrome frame
   - Mini website layout preview
   - Style-specific visual treatment

4. **Mixed Style Section**
   - Combined color palettes
   - Blended characteristics
   - Example hybrid website

## Functionality Specification

### Core Features

1. **Tab Navigation**: Click to switch between 30 styles
2. **Category Filtering**: Group by Classic, Contemporary, Typography, Expressive, Tech, Brand
3. **Mixed Styles**: 6 pre-curated style combinations
4. **Visual Preview**: Real-time update of example website based on selected style
5. **Color Palette Display**: Copy-able hex codes

### User Interactions

- Click tab → animate to new style view
- Hover palette color → show hex tooltip
- Click "Copy" → copy hex to clipboard
- Scroll sidebar → smooth scroll with fade edges

### Data Structure

Each style includes:
```json
{
  "id": "swiss",
  "name": "Swiss / International Style",
  "category": "classic",
  "description": "Grid-based, clean typography, objective clarity",
  "colors": ["#ff0000", "#000000", "#ffffff", ...],
  "fonts": ["Helvetica Now", "Inter"],
  "characteristics": ["Grid systems", "Asymmetry", "Sans-serif"],
  "exampleWebsite": "Corporate/SaaS"
}
```

## Visual Add-ons Tab (25)

The Styles DB defines a page's direction. The Visual Add-ons library is the finishing layer that sits on top: atmosphere, surface depth, motion, type treatments, and interaction chrome. Every add-on is style-agnostic — it drops into any of the 150 directions.

### Structure

- **Route**: `#/addons`, `#/addons?cat=motion`, `#/addons/<id>`
- **Categories**: Atmosphere, Surface & Depth, Motion, Type & Texture, Chrome & Interaction — five add-ons each.
- **Card**: lazy live preview rendered at a 960×800 desktop viewport and scaled to fit, category chip, intensity dots, tagline, best-on surfaces.
- **Detail**: full live demo, "what it is" / "why it works", surfaces, compatible Styles DB categories, copyable drop-in snippet, copyable agent prompt, three related add-ons, prev/next.
- **Styles DB integration**: each style detail page lists six add-ons that suit its category, deep-linking to the add-on detail.

### Data

Each add-on record carries: `id`, `n`, `name`, `category`, `tagline`, `what`, `why`, `surface[]`, `intensity`, `worksWith[]` (Styles DB categories), a self-contained `snippet`, an `agentPrompt`, and a `demo` path under `/addons/`.

### Acceptance Criteria

1. ✅ 25 add-ons across 5 categories, all reachable by filter and search
2. ✅ Every card has a live preview that loads lazily and unmounts off-screen
3. ✅ Every detail page has a working full-size demo, snippet copy and prompt copy
4. ✅ Styles DB detail pages recommend add-ons for the selected style
5. ✅ Demos are self-contained: no external fonts, images, libraries or network calls
6. ✅ Every animated add-on has a `prefers-reduced-motion` branch
7. ✅ No runtime errors across the 25 demos at 960×800

## Interactive Elements Tab (25)

The Visual Add-ons tab is the finishing layer; the Interactive tab is the part a visitor can grab. These are 25 full-bleed playgrounds — generative canvases, pointer physics, CSS 3D, type experiments, sound and reveal mechanics — each a single self-contained HTML file with no libraries.

### Structure

- **Route**: `#/interactive`, `#/interactive?cat=spatial`, `#/interactive/<id>`
- **Families**: Generative Art, Pointer & Physics, 3D & Depth, Type & Image, Play & Reveal — five elements each.
- **Card**: lazy live preview of the actual running piece at a 960×800 desktop viewport, scaled to fit; family chip, intensity dots, tagline, best-on surfaces.
- **Detail**: full live demo with its own controls, "what it is" / "why it works", surfaces, compatible Styles DB categories, copyable core loop, copyable agent prompt, three related elements, prev/next.
- **Navigation**: the Interactive tab sits beside Visual Add-ons and cross-links back to it; the Styles DB still recommends the visual finishing layer.

### Data

Each element record carries: `id`, `n`, `name`, `category`, `group: 'interactive'`, `tagline`, `what`, `why`, `surface[]`, `intensity`, `worksWith[]`, a `snippet` holding the core loop, a `prompt`, and a `demo` path under `/interactive/`.

### Performance

- Previews mount only when near the viewport and unmount off-screen.
- Every canvas caps `devicePixelRatio` at 2 and clears with a low-alpha fill instead of allocating per frame.
- The Voronoi mosaic is O(n²) and capped at 110 seeds to hold 60fps.
- Audio only starts after a user gesture; no autoplay.

### Interactive Acceptance Criteria

1. ✅ 25 elements across 5 families, all reachable by filter and search
2. ✅ Every card runs a live preview that loads lazily and unmounts off-screen
3. ✅ Every detail page has a working full-size demo, core-loop copy and prompt copy
4. ✅ All 25 demos interact: drag, click, keyboard or sliders change the output
5. ✅ Demos are self-contained: no external fonts, images, libraries or network calls
6. ✅ No runtime errors across the 25 demos at 1280×633 and 960×800
7. ✅ Touch and pointer input both work; controls remain reachable on narrow viewports

## Acceptance Criteria

1. ✅ All 30 styles accessible via tabs
2. ✅ Each style shows name, description, colors, fonts, characteristics
3. ✅ Visual website mockup updates per style
4. ✅ 6 mixed style combinations included
5. ✅ Smooth animations between tabs
6. ✅ Responsive on tablet/mobile
7. ✅ Copy color functionality works
8. ✅ Professional, distinctive dashboard aesthetic


## Agentic UX Family (Interactive 126–130)

A sixth Interactive family for agent-facing UI patterns found in the 2026 design and
video tooling repos. Five self-contained demos live under `public/interactive/` and
are registered in `src/data/interactiveAddonsExtra3.ts`:

- **Motion Personality Lab** — Playful / Premium / Corporate / Energetic presets update
  duration, cubic-bezier easing and overshoot, replay a three-layer canvas demo, and
  redraw the timeline bars and easing graph.
- **Frame Scrubber** — a deterministic 144-frame, 24fps canvas composition with a
  scrubbable playhead, exact frame/timecode readout and scene markers.
- **Proof Gate** — five real DOM checks (contrast, 44px target, overflow,
  reduced-motion branch, accessible name) gate the Ship button; two fault-injection
  toggles make it lock again.
- **Contract Tabs** — five executable artifacts with WAS/NOW copy, a dark code viewer,
  line numbers, copy control and keyboard tab navigation.
- **Live Storyboard** — a simulated video run with five stages, four scene cards,
  spend/budget readout, revision count, live log and an approval gate that pauses the
  run before edit and render.

Acceptance criteria: all five load at 960×800 without overflow or console errors,
work on phone widths, expose keyboard controls, and have a static path under
`prefers-reduced-motion`.
