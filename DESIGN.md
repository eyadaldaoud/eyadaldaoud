---
name: "Eyad — GitHub Profile"
description: "Museum Catalog: an open museum catalog of selected work — four projects as gallery plates and wall labels, shipped as linked SVG panels inside GitHub Markdown."
colors:
  primary: "#1D4ED8"
  gallery: "#F7F5EF"
  white: "#FFFFFF"
  ink: "#1F2933"
  stone: "#D8D2C4"
typography:
  display:
    fontFamily: "Archivo, Arial, sans-serif"
    fontSize: "48px"
    fontWeight: 800
    lineHeight: 1
  headline:
    fontFamily: "Archivo, Arial, sans-serif"
    fontSize: "34px"
    fontWeight: 800
    lineHeight: 1.1
  title:
    fontFamily: "Archivo, Arial, sans-serif"
    fontSize: "24px"
    fontWeight: 700
    lineHeight: 1.1
  body:
    fontFamily: "Archivo, Arial, sans-serif"
    fontSize: "22px"
    fontWeight: 400
    lineHeight: 1.18
  label:
    fontFamily: "Archivo, Arial, sans-serif"
    fontSize: "18px"
    fontWeight: 700
    lineHeight: 1.3
  action:
    fontFamily: "Archivo, Arial, sans-serif"
    fontSize: "21–24px"
    fontWeight: 700
rounded:
  page: "0px"
spacing:
  sm: "8px"
  md: "16px"
  lg: "24px"
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.white}"
    rounded: "{rounded.page}"
  button-secondary:
    backgroundColor: "{colors.white}"
    textColor: "{colors.primary}"
    rounded: "{rounded.page}"
---

# Design System: Eyad — GitHub Profile

## Overview
**Creative North Star: "Museum Catalog"**

The profile is an open museum catalog: four real projects lead as gallery plates and wall labels, not a terminal or a card grid. Like a quiet gallery where each project has its own wall label, visitors open a catalog, see Eyad once, explore four full-width project spreads with direct links, then reach portfolio and repository contact links.

This world replaces the previous Source Stage system. The profile must not look like a generic developer portfolio, a dark terminal, a dense phone layout, or a collection of excessive panels and effects.

**Key Characteristics:**
- Full-width linked SVG panels carry the entire visual world; GitHub Markdown strips custom CSS, font colors, and table backgrounds.
- Square pages with crisp 1–2px ink borders; flat throughout — no shadows, gradients, glows, or rounded corners.
- Warm gallery white and pure white surfaces, ink reading text, and a single cobalt accent.
- Eyad-only naming; projects-and-contact-only scope — toolkit and GitHub activity are removed.

## Colors
A warm, printed-catalog palette: gallery neutrals carry the surfaces while one confident cobalt accent marks links, labels, and actions.

### Primary
- **Cobalt** (#1D4ED8): The single accent. Role eyebrows, technology lines, link and action buttons, plate linework, and secondary button borders. Never used for body text. Contrast: 6.15:1 on gallery white, 6.7:1 on pure white.

### Neutral
- **Gallery** (#F7F5EF): The warm gallery-wall background of the header, project spreads, and footer panels.
- **White** (#FFFFFF): Plate interiors and secondary action-button fills — the gallery's clean paper.
- **Ink** (#1F2933): All reading text and the crisp 1–2px borders on panels and plates.
- **Stone** (#D8D2C4): The 2px vertical gutter rules that divide each spread into plate and wall label.

**The One Accent Rule.** Cobalt is the only chromatic color in the system; every surface and reading text stays within gallery, white, ink, and stone.

**The Flat Frame Rule.** Every panel is a square, flat, bordered plate — no shadows, gradients, glows, blur, or rounded corners anywhere.

## Typography
**Display / Body / Label Fonts:** Archivo (variable, weight 100–900) is embedded as a base64 data URI (`data:font/woff2;base64,…`) inside every catalog SVG, so no external font fetch is required; the source files remain in `assets/fonts/` (`archivo-latin.woff2`, `archivo-latin-ext.woff2`, provenance: impeccable font-fetch), with Arial and generic sans-serif fallbacks. A calm grotesque sans with the character of a printed exhibition catalog.

Sizes below are SVG viewBox units on the 640-wide panel canvas; GitHub scales each panel to its container width.

### Hierarchy
- **Display** (800, 48px): The "Eyad" name in the catalog header — shown exactly once.
- **Headline** (800, 34px): Project names and the "Contact" footer title — the wall-label titles.
- **Title** (700, 24px): The header tagline, set on two lines — "Selected work" / "in four plates."
- **Body** (400, 22px): Wall-label project descriptions and the footer tagline.
- **Label** (700, 18px, cobalt): Role eyebrows, technology lines, and side labels ("PROJECT PLATES", "PORTFOLIO + REPOSITORIES").
- **Action** (700, 21–24px): Button captions — 21px inside project spreads, 22px on the portfolio and repositories panels, 24px on the source panel.

## Layout
Every panel is a full-width linked SVG on a 640-unit viewBox, stacked as rows of a single-column GitHub table with no gaps. Because GitHub keeps multi-cell table rows side-by-side on phones and strips custom CSS, each panel carries its own complete composition: the project spread pairs a geometric plate on the left (280×312 at 24,24) with a wall label on the right (from x=344), divided by a 2px stone gutter at the center. Panel heights: header 640×190 with a two-line title, project spreads 640×360, action buttons 640×80, footer 640×150. The catalog header links to the first project spread (`#user-content-selected-work`); the vestigial contact anchor was removed. On phones the full-width SVGs scale down proportionally as single images — nothing reflows.

## Elevation & Depth
Flat by design: no shadows, glows, gradients, or blur anywhere. Depth comes from tonal layering alone — gallery white panels, pure white plates, ink borders, and the stone gutter.

**Shadow Vocabulary:** None. Do not introduce `box-shadow`, filters, or gradient fills in any panel.

## Shapes
Square pages with zero corner radius (0px) everywhere. Borders are crisp and precise: a 1px ink frame at 25% opacity inset in each panel, 1px solid ink around plates, and 2px solid cobalt on secondary action buttons. The 2px stone gutter is the only divider inside a spread.

## Components
**Catalog Header** — a full-width gallery panel (640×190) carrying the Eyad name (display), the two-line cobalt role eyebrow, the two-line title tagline, and a right-aligned "PROJECT PLATES" block with the note "Four projects. Real links.", split by the stone gutter. The whole header links to the first project spread.

**Project Spread** (signature component) — a full-width linked panel (640×360): a square white plate (280×312) with a 1px ink border and an honest geometric motif on the left; a wall label on the right with the project name (headline), description (body, 22px), technology line (label, cobalt, 18px), and a primary action button (272×54, cobalt fill, 21px white caption). The whole spread links to the project's live or source destination.

**Action Buttons** — two forms. Primary: solid cobalt fill with a white 21px label (OPEN LIVE / OPEN SOURCE), sitting inside the spread. Secondary: full-width white panels (640×80) with a 2px cobalt border and cobalt label — SOURCE at 24px, PORTFOLIO / EYAD.VERCEL.APP and PROJECTS / BROWSE REPOSITORIES at 22px.

**Contact Footer** — a gallery panel (640×150) with the Contact headline, the closing tagline "Building useful things, one thoughtful detail at a time." set on two lines (body, 22px), and the cobalt "PORTFOLIO + REPOSITORIES" label (18px).

## Do's and Don'ts
### Do:
- **Do** display the name as "Eyad" only — never "Eyad Aldaoud" or "EYAD_ALDAOUD"; GitHub usernames and URLs stay unchanged.
- **Do** ship every panel as a static, full-width linked SVG with descriptive alt text; the SVGs carry the whole visual world because GitHub strips custom CSS, font colors, and table backgrounds.
- **Do** keep Archivo embedded as a base64 data URI inside every catalog SVG; the `assets/fonts/` files remain the source and provenance (impeccable font-fetch), and no external font fetch is required.
- **Do** keep the scope to projects and contact only; toolkit and GitHub activity stay removed.
- **Do** keep the header link targeting the first project spread (`#user-content-selected-work`); the vestigial contact anchor stays removed.

### Don't:
- **Don't** introduce shadows, gradients, glows, blur, or rounded corners; the flat catalog world explicitly replaced the previous system.
- **Don't** rely on custom CSS, HTML font colors, or table backgrounds in README.md — GitHub strips them.
- **Don't** split a project spread across table cells; GitHub keeps rows side-by-side on phones, so each spread must be one self-contained full-width SVG.
- **Don't** fabricate metrics, testimonials, employers, or claims; project names, descriptions, technologies, and destinations are the source of truth.
