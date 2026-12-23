---
version: alpha
name: Portfolio Nightshift
description: Dark, editorial portfolio system inspired by the supplied Observ landing page. Visual values are provisional and must be checked against the real portfolio content and WCAG contrast before implementation.
colors:
  primary: "#F4C84A"
  primary-foreground: "#17140A"
  background: "#080909"
  foreground: "#F4F2EB"
  card: "#111313"
  card-foreground: "#F4F2EB"
  secondary: "#191B1B"
  secondary-foreground: "#E7E8E4"
  muted: "#191B1B"
  muted-foreground: "#A4A7A3"
  accent: "#58D6AE"
  accent-foreground: "#07130F"
  destructive: "#F16D78"
  destructive-foreground: "#1A080A"
  border: "#292C2B"
  input: "#292C2B"
  ring: "#F4C84A"
  popover: "#111313"
  popover-foreground: "#F4F2EB"
  surface-elevated: "#151818"
typography:
  display:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "6rem"
    fontWeight: 700
    lineHeight: 0.98
    letterSpacing: "-0.055em"
  h1:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "4rem"
    fontWeight: 700
    lineHeight: 1.02
    letterSpacing: "-0.045em"
  h2:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "3rem"
    fontWeight: 650
    lineHeight: 1.08
    letterSpacing: "-0.035em"
  h3:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.375rem"
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: "-0.02em"
  body-lg:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 400
    lineHeight: 1.65
  body:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.65
  label:
    fontFamily: "Inter, ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.6875rem"
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: "0.14em"
rounded:
  sm: "0.5rem"
  md: "0.875rem"
  lg: "1.25rem"
  xl: "1.75rem"
  full: "9999px"
spacing:
  1: "0.25rem"
  2: "0.5rem"
  3: "0.75rem"
  4: "1rem"
  6: "1.5rem"
  8: "2rem"
  10: "2.5rem"
  12: "3rem"
  16: "4rem"
  20: "5rem"
  24: "6rem"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.primary-foreground}"
    rounded: "{rounded.full}"
    padding: "0.75rem 1.25rem"
  button-secondary:
    backgroundColor: "{colors.secondary}"
    textColor: "{colors.secondary-foreground}"
    rounded: "{rounded.full}"
    padding: "0.75rem 1.25rem"
  card:
    backgroundColor: "{colors.card}"
    textColor: "{colors.card-foreground}"
    rounded: "{rounded.lg}"
    padding: "1.5rem"
  card-featured:
    backgroundColor: "{colors.surface-elevated}"
    textColor: "{colors.foreground}"
    rounded: "{rounded.xl}"
    padding: "2rem"
---

## Overview

Portfolio Nightshift is a provisional design system for a personal professional portfolio. It borrows the reference's dark canvas, oversized editorial headline, restrained warm highlight, mint status accent, thin separators, spacious sections, and modular rounded surfaces. It does **not** borrow SaaS copy, subscription metrics, or product-dashboard content.

This file is the human-readable design contract. Values are starting tokens, not measured source values or approved brand decisions. Validate the palette, contrast, type rendering, and responsive behavior with actual portfolio content before calling the system final. UI direction can be revised after the profile and project material are confirmed.

## Colors

- **Background / foreground:** `#080909` and `#F4F2EB` create the base dark canvas and warm near-white text.
- **Primary:** `#F4C84A` is the single high-emphasis action/highlight color. Use sparingly; do not color every heading or link.
- **Accent:** `#58D6AE` marks positive state or small supporting highlights, not a second competing CTA.
- **Muted:** `#A4A7A3` is supporting text. Verify contrast against every surface before implementation; replace with a lighter value if it misses WCAG AA.
- **Surface / border:** charcoal surfaces and low-emphasis borders separate content without bright outlines.
- **Destructive:** reserved for errors only; portfolio pages may not need it.

Use semantic pairs for components (`primary` / `primary-foreground`, `card` / `card-foreground`). Do not use raw hex values inside component markup when a semantic token exists. Status colors must not be the only way to communicate meaning.

## Typography

Use a neutral sans-serif stack, large tightly-set display headings, calm readable body copy, and small uppercase tracked labels only for metadata/eyebrows. Avoid turning long paragraphs into uppercase. Keep body line-height generous and measure text to a readable line length. Inter is a provisional stack choice; no font asset or external font request is mandated.

## Layout

- Use a consistent centered content container with a readable maximum width; allow the hero artwork and project media to extend within that grid where useful.
- Keep section spacing generous and consistent. Use the spacing scale rather than one-off gaps.
- Use two-column hero only when the supplied profile/project media supports it; collapse to one column on narrow screens.
- Prefer a portfolio-native sequence: identity and focus → selected work → case-study evidence → about/experience as relevant → contact.
- Let project media be the visual anchor. Do not invent dashboard panels or KPI widgets to imitate the reference.
- Use subtle dividers to separate major chapters; preserve content order when responsive.

## Elevation & Depth

Use one or two surface levels (`card`, `surface-elevated`), a subtle border, and restrained shadow or glow. Reserve accent glow for a primary action or a featured visual. Avoid strong blur or glow behind body text. Images may use intentional crop and overlap, but must remain understandable and must not obscure project context.

## Shapes

- Buttons and compact status chips: pill shape.
- Standard cards: medium/large radius.
- Featured project media: larger radius.
- Keep radius consistent across shadcn/ui components and custom wrappers. Avoid mixing many unrelated corner radii.

## Components

Start from shadcn/ui primitives and customize through semantic tokens, not duplicated bespoke components. Likely components: `Button` for primary/secondary actions, `Card` for project summaries, `Badge` for category/status labels, `Separator` for section boundaries, and accessible `NavigationMenu` or plain links for site navigation. Add only components required by real content. Use `Dialog`, carousel, charts, and form components only if a confirmed user journey needs them.

### Component behavior

- Primary action is visually distinct; secondary action stays quiet.
- Links have a visible focus state and clear destination label.
- Cards are not clickable unless their interaction is obvious; if clickable, provide one clear focusable link target.
- Hover is enhancement only; all content and actions remain available on touch and keyboard.
- Respect reduced-motion preferences; avoid autoplaying or essential motion.

## Do's and Don'ts

### Do

- Use one clear accent hierarchy: warm yellow for primary emphasis, mint for restrained positive state.
- Keep project evidence, role, and outcome close together.
- Use real screenshots, artifacts, or approved photography as project proof.
- Check color contrast and focus visibility on the rendered components.
- Build mobile layout from the same content hierarchy, not a separate hidden experience.

### Don't

- Don't reproduce Observ branding, copy, data, logos, or unsupported claims.
- Don't invent portfolio metrics, client logos, endorsements, or project outcomes.
- Don't use yellow for every interactive element or mint for decorative noise.
- Don't rely on color alone for status, or on hover for key information.
- Don't use tiny all-caps text for meaningful content.
- Don't add motion, gradients, glass effects, or extra token variants without a clear purpose.

## Implementation mapping: shadcn/ui + Tailwind CSS

Use shadcn/ui CSS variables as the semantic source of truth and map them to Tailwind utilities. The following is a contract for a future implementation, not an instruction to create the app now.

- In `globals.css`, define semantic custom properties under `:root`. This system currently specifies dark values only; set `color-scheme: dark` when implementing it and do not imply a theme switch or add a light theme without a design decision.
- Keep shadcn semantic names aligned: `--background`, `--foreground`, `--card`, `--card-foreground`, `--popover`, `--popover-foreground`, `--primary`, `--primary-foreground`, `--secondary`, `--secondary-foreground`, `--muted`, `--muted-foreground`, `--accent`, `--accent-foreground`, `--destructive`, `--border`, `--input`, and `--ring`. Define a token before any component references it. Add chart/sidebar tokens only if actual UI needs them.
- With Tailwind CSS v4, map semantic variables through top-level `@theme inline` aliases such as `--color-background: var(--background)` and `--color-foreground: var(--foreground)`. This enables `bg-background`, `text-foreground`, `border-border`, and related utilities. Keep `@theme inline` outside `:root` and `.dark`; theme values remain CSS custom properties.
- Define one base `--radius` and document the mapping to shadcn radius utilities/components when implementing. Avoid separate, divergent radius values in component code.
- Use shadcn components as copied/owned source, then adjust component classes only where the token contract does not suffice.
- Do not maintain a second independent palette in a separate DTCG JSON file for this single portfolio unless cross-tool token exchange or multi-platform output becomes an actual need.

## Accessibility gate

Target WCAG 2.2 AA as a project goal. Before implementation approval, test all foreground/background combinations (including button, muted text, focus, hover, and disabled states) against applicable contrast requirements. The token hex values above are provisional; the design-md linter can catch basic component foreground/background pairs, but full page and interaction-state verification still requires broader automated and manual testing.
