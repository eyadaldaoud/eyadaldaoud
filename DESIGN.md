---
name: "Eyad Aldaoud — GitHub Profile"
description: "Source Stage: a projector-black live code buffer with phosphor syntax, scanline depth, and an amber cursor, shipped as linked SVG panels inside GitHub Markdown."
colors:
  projector-black: "#080B0A"
  buffer: "#0D0D0D"
  phosphor-green: "#39FF88"
  syntax-magenta: "#FF4FD8"
  flash-amber: "#FFB000"
  off-white: "#E8F0E9"
  muted-green-gray: "#A8B8AE"
typography:
  display:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
    fontSize: "42px"
    fontWeight: 700
  headline:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
    fontSize: "32px"
    fontWeight: 700
  title:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
    fontSize: "26px"
    fontWeight: 700
  body:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
    fontSize: "22px"
    fontWeight: 400
  label:
    fontFamily: "ui-monospace, SFMono-Regular, Menlo, Consolas, monospace"
    fontSize: "16px"
    fontWeight: 700
rounded:
  panel: "0px"
spacing:
  sm: "8px"
  md: "16px"
  lg: "20px"
components:
  panel:
    backgroundColor: "{colors.projector-black}"
    textColor: "{colors.off-white}"
    rounded: "{rounded.panel}"
  button-nav:
    backgroundColor: "{colors.projector-black}"
    textColor: "{colors.phosphor-green}"
    rounded: "{rounded.panel}"
    padding: "16px 24px"
  button-nav-toolkit:
    backgroundColor: "{colors.projector-black}"
    textColor: "{colors.syntax-magenta}"
    rounded: "{rounded.panel}"
    padding: "16px 24px"
  button-nav-contact:
    backgroundColor: "{colors.projector-black}"
    textColor: "{colors.flash-amber}"
    rounded: "{rounded.panel}"
    padding: "16px 24px"
  button-action-live:
    backgroundColor: "{colors.projector-black}"
    textColor: "{colors.phosphor-green}"
    rounded: "{rounded.panel}"
    padding: "16px 24px"
  button-action-source:
    backgroundColor: "{colors.projector-black}"
    textColor: "{colors.syntax-magenta}"
    rounded: "{rounded.panel}"
    padding: "16px 24px"
  button-action-portfolio:
    backgroundColor: "{colors.projector-black}"
    textColor: "{colors.flash-amber}"
    rounded: "{rounded.panel}"
    padding: "16px 24px"
  button-action-repositories:
    backgroundColor: "{colors.projector-black}"
    textColor: "{colors.phosphor-green}"
    rounded: "{rounded.panel}"
    padding: "16px 24px"
---

# Design System: Eyad Aldaoud GitHub Profile — Source Stage

## Overview

**Creative North Star: "Source Stage"**

The profile is a live code buffer, not a portfolio page. Every panel is a square, projector-black terminal surface carrying phosphor syntax: project names in phosphor green, technology stacks in syntax magenta, body copy in off-white, and a single static amber cursor that introduces the four project lanes — the projects themselves, not a hero above generic cards.

Depth is flat. There are no shadows, glows, or gradients anywhere in the system; depth comes from an 8×4 scanline texture, 1px borders, and sparse glitch nicks. Components are immediate, precise stage controls: each linked SVG panel is a button, a lane, or a readout, and its accent color tells you what kind of destination it opens.

The old dark gradient banner is explicitly rejected. The previous `assets/profile-banner-engineer.svg` (blue/violet gradients) is preserved in the repo for reference but unused; nothing in the current README references it.

**Key Characteristics:**
- Projector-black live code buffer with phosphor syntax, scanline depth, and an amber cursor
- Flat elevation: scanline and 1px border depth only, no shadows or gradients
- Square panels and precise stage controls; every panel is a linked, static SVG
- Monospace-only typography on a 640-unit viewBox, scaled to 100% width

## Colors

The palette is a phosphor terminal: one dominant green, two accents (magenta and amber) with strict roles, and neutral blacks and whites with a green cast.

### Primary
- **Phosphor Green** (#39FF88): project names, section titles (`TOOLKIT`, `GITHUB_ACTIVITY.LOG`), the WORK navigation button, LIVE buttons, scanline strokes, and default 1px panel borders (22% opacity, 65% when active).

### Secondary
- **Syntax Magenta** (#FF4FD8): technology stack lines, section kickers (`INTERFACES`, `CONTRIBUTION STREAK`), the TOOLKIT navigation button, SOURCE buttons, and inactive lane numbers.

### Tertiary
- **Flash Amber** (#FFB000): the static cursor, the active lane's border and number, destination labels (`OPEN LIVE`, `OPEN SOURCE`), the CONTACT navigation button, the contact panel title, and the PORTFOLIO button.

### Neutral
- **Projector Black** (#080B0A): the base fill of every panel and the scanline pattern base. The entire profile sits on this black.
- **Buffer** (#0D0D0D): the code-buffer surface value from the Source Stage world definition; used where a panel interior must sit a step above projector black (active or pressed states).
- **Off-White** (#E8F0E9): body copy, project descriptions, the `selected_work.ts` display line, and the contact tagline.
- **Muted Green-Gray** (#A8B8AE): secondary text — role lines, header subcopy, and provenance/source lines.

**The Amber Cursor Rule.** Flash amber marks exactly one live thing at a time: the cursor, the active lane, or the primary destination. Its scarcity is what makes it read as "live."

## Typography

**Display Font:** ui-monospace stack (SFMono-Regular, Menlo, Consolas, monospace) — the only family in the system
**Body Font:** same monospace stack
**Label/Mono Font:** same monospace stack, bold, for all labels and buttons

**Character:** one monospace voice at every size. The system reads as a code editor because it is typeset like one: bold green identifiers, magenta metadata, amber status, off-white prose. All sizes below are SVG viewBox units on a 640-wide canvas.

### Hierarchy
- **Display** (700, 42px): the `selected_work.ts` buffer title with its amber cursor block. Appears once, in the header panel.
- **Headline** (700, 32–34px): project names, `EYAD_ALDAOUD`, `TOOLKIT`, `GITHUB_ACTIVITY.LOG`, `CONTACT`. Section and project identity.
- **Title** (700, 26–28px): button labels (LIVE, SOURCE, PORTFOLIO, PROJECTS); navigation labels sit at 22px.
- **Body** (400, 22px, tight terminal leading — 22px baseline shift on 22px type): project descriptions and the contact tagline, wrapped at ~42 characters.
- **Label** (700, 16–18px): technology stacks, kickers, destination labels, navigation buttons. **Provenance** (400, 12–14px): dates and source lines.

**The One Keyboard Rule.** Every glyph on the profile is monospace. No proportional or decorative second family — not even for emphasis.

## Layout

README.md is an HTML table of linked SVG panels, because GitHub strips custom CSS, font colors, and table backgrounds — the panels themselves carry the entire visual world.

- **Rows:** full-width panels (header, four project lanes, toolkit, activity header and snapshot, contact) span all six columns; navigation is a three-up row of 200×60 panels (two columns each); action buttons are two-up rows of 400×80 panels (three columns each).
- **Canvas:** every panel shares a 640-unit viewBox width (navigation 200, buttons 400) and scales to 100% of its column via `width="100%"`.
- **Phone:** single-column stack; panels scale down proportionally. The accepted phone-type decision: project body copy is 22px on the 640 viewBox (about 12px at a 390px viewport) — stage-scale desktop panels are preferred over tiny phone text.
- **Anchors:** GitHub prefixes generated heading anchors with `user-content-`, so section links use explicit targets (`<a id="selected-work">`) and prefixed hrefs (`#user-content-selected-work`).

## Elevation & Depth

No shadows. This system is flat by default: depth is conveyed by the 8×4 scanline pattern (a 1px phosphor-green line at 4.5% opacity over projector black), 1px borders at 22% opacity (65% on active or featured panels, in the panel's accent color), and sparse glitch nicks (magenta and green 2–3px marks at 22% opacity in panel corners). The active project lane is distinguished by an amber border at 65% opacity, not by lift.

**The Flat-By-Default Rule.** No shadows, glows, gradients, or blur anywhere. If depth is needed, it is scanlines, borders, or glitch marks — never elevation.

## Shapes

Square everywhere: zero corner radius on every panel, button, and stat cell. Panels are precise rectangles with 1px borders; the only non-rectilinear marks are the scanline texture, the glitch nicks, and the sixteen-step pattern bars that punctuate each project lane.

## Components

### Stage buttons (navigation and actions)
- **Shape:** square (0 radius), 1px border in the button's accent at 65% opacity, projector-black fill with scanlines
- **Navigation:** WORK (phosphor green), TOOLKIT (syntax magenta), CONTACT (flash amber); 200×60 panels, 22px bold centered labels
- **Actions:** LIVE (phosphor green) and SOURCE (syntax magenta); 400×80 panels, 26px bold centered labels
- **Extended actions:** PORTFOLIO (flash amber, sublabel EYAD.VERCEL.APP) and PROJECTS (phosphor green, sublabel BROWSE REPOSITORIES); 400×80 panels, 28px label + 20px sublabel
- **States:** inside GitHub the panels are static — the linked panel is the control. Accent color, not interaction, carries the button's meaning; hover and focus styling is not expressible and is not required.

### Project lane (signature component)
- 640×160 panel; amber (active) or magenta (inactive) lane number, 32px phosphor-green project name, amber destination label top-right
- 22px off-white description wrapped at ~42 characters; 18px syntax-magenta technology line
- Sixteen-step pattern bars (4px wide, 7px pitch) bottom-right; one amber bar marks the lane's position
- Active lane (01 QuantaLab): amber border at 65% opacity and amber number; inactive lanes: phosphor border at 22%

### Code buffer header
- 640×200 panel; `EYAD_ALDAOUD` 32px phosphor green, role line 16px muted green-gray, `CLIENTS + COLLABORATORS` 16px syntax magenta
- `selected_work.ts` 42px off-white with a static amber cursor block (11×36) and an amber `04 PROJECTS` counter

### Activity panel
- Header panel `GITHUB_ACTIVITY.LOG` (32px phosphor green) with a magenta kicker dated `SNAPSHOT 2026-12-19`
- Snapshot panel: three stat cells (725 total contributions / 1 current streak / 12 longest streak) separated by 1px phosphor dividers at 25% opacity; amber cursor block beside the current streak; provenance line `SOURCE: STREAK-STATS / 2026-12-19` in 12px muted green-gray

### Toolkit and contact panels
- Toolkit (640×250): two magenta-kickered columns (INTERFACES / BACKEND & DATA) of 22px off-white items, amber sign-off lines
- Contact (640×160): amber `CONTACT` title, 22px off-white tagline, 16px phosphor-green destination line

## Do's and Don'ts

### Do:
- **Do** ship every panel as a static, linked SVG with descriptive alt text; GitHub Markdown strips custom CSS, font colors, and table backgrounds, so the SVGs carry the whole visual world.
- **Do** use explicit `<a id="...">` targets with GitHub-prefixed hrefs (`#user-content-selected-work`) for in-page navigation.
- **Do** keep the amber cursor static (no blink); blinking is not reliably expressible in GitHub-rendered images.
- **Do** refresh the activity snapshot periodically: `github-activity.svg` re-renders real streak-stats values fetched 2026-12-19, and both the numbers and the `SNAPSHOT 2026-12-19` date must be updated together.
- **Do** keep `assets/profile-banner-engineer.svg` in the repo as the preserved previous banner; it is intentionally unused by the current README.

### Don't:
- **Don't** reintroduce the old dark gradient banner or any gradient, glow, or shadow decoration; the flat scanline world explicitly replaced it.
- **Don't** rely on custom CSS, HTML font colors, or table backgrounds in README.md — GitHub strips them.
- **Don't** shrink phone text below the stage scale to fit more content; the 22px-on-640-viewBox body copy (~12px at 390px) is the accepted phone-type decision.
- **Don't** fabricate metrics, testimonials, or claims; activity numbers must come from a real, dated fetch.
