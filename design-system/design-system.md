---
name: "Reeferon — Modern Cold Chain Design System"
description: "Clean, high-contrast light-mode B2B logistics design system inspired by modern SaaS fleet platforms, built on the Reeferon structural skeleton."
---

## Overview

This design system defines the high-fidelity visual language for the Reeferon corporate website. It pairs crisp pure-white primary canvases with cool-neutral alternating section bands, deep charcoal-black typography and pill CTAs, subtle emerald-green data highlights, and generous whitespace.

- **Style:** Minimalist high-contrast B2B logistics aesthetic with clean 1px borders, soft card elevation on alternating neutral bands, and generous breathing room.
- **Audience:** B2B cold-chain logistics buyers, food & pharmaceutical enterprises, fleet partners, and prospective employees.

## Colors

Pure white surfaces alternate with cool light-gray bands (`#F6F7F8`), anchored by deep charcoal-black (`#111315`) for primary actions and headings, and subtle emerald green (`#2E9E5B`) reserved for positive performance metrics and chart highlights.

```yaml
colors:
  light:
    primary: "#111315"
    on-primary: "#FFFFFF"
    primary-container: "#262A2E"
    on-primary-container: "#FFFFFF"
    secondary: "#0284C7"
    on-secondary: "#131313"
    secondary-container: "#E0F2FE"
    on-secondary-container: "#075985"
    background: "#FFFFFF"
    on-background: "#111315"
    surface: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F6F7F8"
    surface-container: "#EFF1F3"
    surface-container-high: "#E5E8EC"
    surface-container-highest: "#DCE0E5"
    on-surface: "#111315"
    surface-variant: "#F0F2F5"
    on-surface-variant: "#5C6168"
    outline: "#8C929B"
    outline-variant: "#E5E7EB"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
```

## Typography

Geometric sans-serif display and headline typography (`Plus Jakarta Sans`) with tight negative tracking establishes commanding editorial hierarchy, paired with `Inter` for crisp body copy and UI labels.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 56px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.75px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
```

## Layout & Spacing

A responsive 12-column grid (max-width `1280px`) scales smoothly across desktop, laptop, tablet (2-column), and mobile (1-column stacked) viewports without horizontal overflow. All spacing follows an 8px base rhythm.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 80px
  page-margin: 24px
```

## Elevation & Depth

Clean tonal contrast between pure-white cards (`surface-container-lowest`) and cool-gray section bands (`surface-container-low`), reinforced by crisp 1px `outline-variant` borders and subtle diffused shadows on featured cards.

## Shapes

Modern rounded card corners (`12px`–`16px`) paired with full-pill primary CTA buttons (`9999px`).

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Snappy, subtle hover and focus transitions for interactive buttons, links, and cards.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
```

## Voice & Content Strategy

- **Tone:** Clear, factual, B2B cold-chain logistics terminology.
- **Capitalisation:** Sentence case for body copy and form labels; Title Case for section headings and navigation links.
- **Placeholders:** Descriptive, domain-authentic placeholder text and explicit image placeholder blocks with `alt` / `aria-label` descriptions so content slots are immediately clear to stakeholders and CMS editors.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
