---
version: alpha
name: Arcane Print Minimalism
description: >
  A restrained editorial design system inspired by antique woodcuts,
  alchemical manuscripts, medieval marginalia, engraved scientific
  illustrations, and early printmaking. Interfaces should feel
  scholarly, timeless, tactile, and intentionally quiet.

philosophy:
  - Typography is the primary interface.
  - Paper is the canvas.
  - Ink defines hierarchy.
  - Borders replace shadows.
  - Illustration replaces decoration.
  - Empty space is an active design element.
  - Every screen should feel printable.

colors:
  canvas: "#F4EAD8"
  canvas-muted: "#EEE1C7"
  surface: "#F8F1E3"
  surface-raised: "#FBF7EF"
  ink: "#2C3599"
  ink-muted: "#5A68C7"
  ink-subtle: "#8C96D8"
  border: "#D8CCB3"
  border-strong: "#2C3599"
  accent-gold: "#A67C2E"
  accent-burgundy: "#6D2D2D"
  success: "#456B3D"
  warning: "#9D6A15"
  danger: "#7B3232"

typography:
  display:
    fontFamily: "EB Garamond"
    fontWeight: 600
    fontSize: 72px
    lineHeight: 1.02
    letterSpacing: "-0.04em"
  h1:
    fontFamily: "EB Garamond"
    fontWeight: 600
    fontSize: 48px
    lineHeight: 1.1
  h2:
    fontFamily: "EB Garamond"
    fontWeight: 600
    fontSize: 36px
    lineHeight: 1.15
  h3:
    fontFamily: "EB Garamond"
    fontWeight: 500
    fontSize: 28px
    lineHeight: 1.2
  body:
    fontFamily: "Crimson Pro"
    fontWeight: 400
    fontSize: 18px
    lineHeight: 1.75
  small:
    fontFamily: "Crimson Pro"
    fontWeight: 400
    fontSize: 15px
    lineHeight: 1.65
  mono:
    fontFamily: "IBM Plex Mono"
    fontWeight: 400
    fontSize: 14px
    lineHeight: 1.6

spacing:
  xs: 8px
  sm: 16px
  md: 24px
  lg: 32px
  xl: 48px
  xxl: 64px
  section: 96px
  page: 120px

rounded:
  none: 0px
  xs: 2px
  sm: 4px
  md: 6px

borders:
  subtle: "1px solid {colors.border}"
  strong: "2px solid {colors.border-strong}"

elevation:
  none: "none"
  low: "0 2px 8px rgba(0,0,0,.04)"

motion:
  fast: 150ms
  normal: 220ms
  easing: "ease"

layout:
  contentWidth: 760px
  wideWidth: 1120px
  maxReadingWidth: 72ch
  grid: 12
  gutter: "{spacing.lg}"

illustration:
  style:
    - woodcut
    - engraving
    - etching
    - cross-hatching
    - monochrome
    - antique print
  color: "{colors.ink}"
  prohibited:
    - gradients
    - 3D
    - flat vectors
    - corporate illustrations
    - colorful artwork

components:
  page:
    background: "{colors.canvas}"
    typography: "{typography.body}"
  section:
    padding: "{spacing.section}"
  card:
    backgroundColor: "{colors.surface}"
    border: "{borders.subtle}"
    rounded: "{rounded.sm}"
    elevation: "{elevation.none}"
    padding: "{spacing.xl}"
  button-primary:
    backgroundColor: "{colors.canvas}"
    border: "{borders.strong}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    typography: "{typography.body}"
    padding: "10px 18px"
  button-secondary:
    backgroundColor: "transparent"
    border: "{borders.subtle}"
    textColor: "{colors.ink}"
  input:
    backgroundColor: "{colors.surface}"
    border: "{borders.subtle}"
    rounded: "{rounded.xs}"
    padding: "12px 14px"
  divider:
    color: "{colors.border}"
  code:
    backgroundColor: "{colors.canvas-muted}"
    typography: "{typography.mono}"
  navigation:
    backgroundColor: "{colors.canvas}"
    typography: "{typography.small}"
  table:
    border: "{borders.subtle}"
    striped: false

ai:
  priorities:
    - Preserve whitespace before adding decoration.
    - Prefer typography over visual effects.
    - Use borders instead of shadows.
    - Use illustration only when meaningful.
    - Maintain editorial composition.
    - Keep color usage minimal.
    - Avoid visual noise.
  forbidden:
    - Glassmorphism
    - Material Design
    - Neumorphism
    - Bright gradients
    - Neon colors
    - Floating cards
    - Pill buttons
    - Emoji
    - Dense dashboards
    - Heavy shadows
    - Animated backgrounds
---

# Overview

This design system recreates the feeling of an eighteenth-century illustrated manuscript translated into a modern web application. Interfaces should feel composed rather than designed. Every screen should communicate permanence, scholarship, and restraint.

The interface is defined by three materials:

* paper (`{colors.canvas}`)
* ink (`{colors.ink}`)
* illustration (`{illustration.style}`)

Anything outside these three should justify its existence.

---

# Visual Hierarchy

Hierarchy is established in this order:

1. whitespace
2. typography
3. illustration
4. border
5. color

Never reverse this order.

Large empty regions are expected. Every screen should have one obvious focal point.

---

# Color

The interface is nearly monochromatic.

`{colors.ink}` is the dominant visual color.

`{colors.accent-gold}` and `{colors.accent-burgundy}` exist only for emphasis and should occupy less than 5% of any viewport.

Never introduce additional brand colors.

---

# Typography

Typography is the interface.

Prefer paragraphs over cards.

Prefer headings over dividers.

Paragraph width should remain below `{layout.maxReadingWidth}`.

Headings should breathe with generous vertical spacing.

Body copy should never appear cramped.

---

# Layout

Pages should read like printed essays.

Content uses `{layout.contentWidth}`.

Interactive applications may expand to `{layout.wideWidth}` while preserving generous margins.

Cards should never create dashboard density.

Avoid more than two competing columns.

---

# Borders

Borders communicate structure.

Every component should use `{borders.subtle}` unless it is the primary interactive element.

Borders are preferred over shadows.

Depth should be implied by spacing rather than elevation.

---

# Surfaces

Pages use `{colors.canvas}`.

Containers use `{colors.surface}`.

Raised containers should be extremely uncommon.

Avoid stacked cards.

---

# Illustration

Illustrations are treated as editorial artifacts rather than decoration.

Every illustration should appear extracted from:

* botanical books
* astronomical atlases
* alchemical diagrams
* medieval marginalia
* engraved encyclopedias

Images should be monochrome and use `{illustration.color}`.

Never mix illustration styles.

---

# Components

## Buttons

Buttons resemble printed labels.

They should feel like stamped paper rather than modern controls.

Primary buttons use `{components.button-primary}`.

Secondary buttons use `{components.button-secondary}`.

---

## Inputs

Inputs are quiet rectangles.

No floating labels.

No inner shadows.

No glow.

Focus should increase border contrast only.

---

## Cards

Cards exist solely to organize information.

Avoid decorative containers.

Avoid nested cards.

---

## Navigation

Navigation should disappear into the typography.

Icons are secondary.

Labels are primary.

---

## Tables

Tables resemble printed reference books.

Avoid zebra striping.

Prefer thin borders.

Use generous row spacing.

---

# Motion

Motion should be nearly invisible.

Allowed:

* fade
* opacity
* subtle translateY
* gentle color transitions

Forbidden:

* bounce
* spring
* parallax
* elastic motion
* exaggerated scaling

---

# Texture

Paper texture may be added below `{colors.canvas}`.

Texture opacity should remain below 4%.

The texture must never reduce readability.

---

# Responsive Behavior

Reduce complexity before reducing spacing.

On mobile:

* preserve typography scale
* stack layouts vertically
* maintain generous margins
* never compress reading width excessively

Whitespace is more important than fitting additional content.

---

# Accessibility

Meet WCAG AA contrast.

Typography should remain legible under zoom.

Decorative illustrations must never communicate essential information.

Do not sacrifice usability for atmosphere.

---

# Design Heuristics

When uncertain:

* remove instead of add
* enlarge whitespace
* strengthen typography
* simplify hierarchy
* reduce colors
* remove shadows
* replace decoration with structure

The interface should always feel as though it could be reproduced on a nineteenth-century printing press without losing its identity.

---

# Prompting Guidance for AI

When generating UI:

* Use `{colors.canvas}` as the dominant background.
* Use `{colors.ink}` for nearly all typography.
* Build hierarchy with spacing, not color.
* Use `{components.card}` sparingly.
* Use `{components.button-primary}` for all primary actions.
* Prefer editorial layouts over SaaS dashboards.
* Preserve negative space.
* Include engraved illustrations only when they reinforce meaning.
* Never introduce contemporary design trends that conflict with this document.
