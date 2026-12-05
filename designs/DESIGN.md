---
name: "Thao Homes Residential"
description: "An editorial, warm-architectural design system for a full-spectrum residential real estate brokerage with full light and dark mode parity."
---

## Overview

**Thao Homes** is a residential real estate brokerage spanning urban apartments and condos, suburban family homes, and architectural estates. The interface balances editorial warmth with crisp transactional clarity: buyers can scan pricing, square footage, and availability status at a glance while feeling the calm authority of an architectural monograph.

The design style is **Warm Architectural Minimalism**—generous alabaster surfaces in light mode, deep forest-charcoal surfaces in dark mode, hairline dividers instead of heavy drop shadows, and a serif-plus-humanist typographic hierarchy that pairs editorial gravitas with effortless legibility.

## Colors

The palette is anchored by **Deep Forest** (`#012D1D` / `#1B4332`) for primary actions and architectural authority, paired with **Terracotta** (`#97472E` / `#C86D51`) for featured status tags and warm accents. Surfaces step gently from Warm Alabaster (`#F9FAF6`) to pure white cards (`#FFFFFF`) in light mode, and from Deep Obsidian Moss (`#121412`) to Charcoal Slate (`#1E201E`) in dark mode—avoiding pure `#000000` to prevent text halation.

- **Primary:** Deep Forest conveys trust, permanence, and residential calm.
- **Secondary / Accent:** Terracotta highlights active status badges, featured listings, and warm interactive moments.
- **Surfaces:** Tonal container steps (`surface-container-low`, `surface-container`, `surface-container-high`) separate filter rails, cards, and specification panels without visual clutter.

```yaml
colors:
  success: "#2D6A4F"
  on-success: "#FFFFFF"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  light:
    primary: "#012D1D"
    on-primary: "#FFFFFF"
    primary-container: "#1B4332"
    on-primary-container: "#FFFFFF"
    secondary: "#97472E"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFDBD0"
    on-secondary-container: "#5B1A05"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    background: "#F9FAF6"
    on-background: "#1A1C1A"
    surface: "#F9FAF6"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F3F4F1"
    surface-container: "#EEEEEB"
    surface-container-high: "#E8E8E5"
    on-surface: "#1A1C1A"
    on-surface-variant: "#414844"
    outline: "#717973"
    outline-variant: "#C1C8C2"
  dark:
    primary: "#A5D0B9"
    on-primary: "#0E3727"
    primary-container: "#1B4332"
    on-primary-container: "#CFEFE0"
    secondary: "#FFB59F"
    on-secondary: "#5B1A05"
    secondary-container: "#793019"
    on-secondary-container: "#FFDBD0"
    error: "#FFB4AB"
    on-error: "#690005"
    background: "#121412"
    on-background: "#E2E3E0"
    surface: "#121412"
    surface-container-lowest: "#0C0F0D"
    surface-container-low: "#1A1C1A"
    surface-container: "#1E201E"
    surface-container-high: "#282A29"
    on-surface: "#E2E3E0"
    on-surface-variant: "#C1C8C2"
    outline: "#8B938D"
    outline-variant: "#414844"
```

## Typography

A three-role typographic hierarchy pairs **Fraunces** (an expressive, soft-serif display face) for page titles and property headlines with **Plus Jakarta Sans** for UI controls, filters, and editorial copy, and **JetBrains Mono** for tabular pricing, bedroom/bathroom counts, and square footage.

```yaml
typography:
  display-lg:
    fontFamily: "Fraunces"
    fontSize: 48px
    fontWeight: 600
    lineHeight: 56px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 40px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Fraunces"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Fraunces"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-sm:
    fontFamily: "Fraunces"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "JetBrains Mono"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: -0.2px
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

The desktop shell uses a **1280px max-width centered container** with `32px` horizontal page padding on desktop and `16px` on mobile. On the Listings page, a persistent `280px` left-sidebar filter rail sits beside a spacious 2-column property card grid (`24px` gutter). On Detail, About, Blog, and Contact pages, asymmetric 12-column grids pair editorial photography with clean reading columns (`45–75` characters per line).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 32px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering** and **1px hairline borders** (`outline-variant`) rather than heavy drop shadows. Cards sit on `surface-container-lowest` against a `surface` page ground, with subtle border darkening on hover. Sticky headers and inquiry docks use solid surface backgrounds with a bottom or perimeter hairline border—never glassmorphism or backdrop blur.

## Shapes

Soft architectural corners keep photography and containers crisp without feeling harsh: `8px` on property cards and feature panels, `6px` on buttons and form inputs, and `4px` on status tags and bedroom chips.

```yaml
rounded:
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  xl: 16px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and understated. Hover states on property cards, filter chips, and buttons animate color, border, and subtle image scale (`transform`) within `150ms`. Never animate layout properties (`width`, `height`, `top`, `left`). Respect `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone:** Knowledgeable, transparent, and understated—never hype-driven or generic ("Elevate", "Reimagine", "Dream Home").
- **Capitalisation:** Sentence case for headings, filters, and buttons; uppercase reserved only for micro-labels (`11px`).
- **Numbers & Pricing:** Full dollar figures with commas (`$1,450,000`, `$4,200/mo`) in `tabular-nums`, concise bed/bath/sqft specs (`3 Bed · 2.5 Bath · 2,140 sq ft`).
- **Actions:** Clear verb-led labels (`Schedule a Tour`, `View Property`, `Reset Filters`, `Send Inquiry`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Select** → `@components/select.html` — `select-native`, `select-custom`
