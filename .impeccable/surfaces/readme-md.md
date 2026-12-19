---
version: 1
slug: "readme-md"
primary_target: "README.md"
related_targets: []
---

# GitHub profile landing page

Scope: replace the visual world of `README.md` while preserving every current project, description, technology, link, toolkit item, activity widget, portfolio destination, repository destination, and tagline.
Visitor mode: Experience. Audience: clients and collaborators. Job: explore selected work and choose a real project or contact destination.
Proof: the four existing projects and their actual destinations; no invented metrics or claims.
Constraints: GitHub Markdown sanitizes custom CSS, font colors, and table backgrounds. Use linked SVG panels with meaningful alt text and real HTML links. Phone readability decision: project body copy is 22px on a 640 viewBox (about 12px at 390px), accepting stage-scale desktop panels rather than tiny phone text. All shipping assets are static; the cursor does not blink. Activity is a dated snapshot and needs periodic refresh.
Chosen direction: Source Stage, the dealt algorave-source-floor world. Memorable moment: the amber cursor in `selected_work.ts` introduces four pattern lanes that are the projects themselves.
Unresolved: none before implementation; final rendered GitHub behavior must be verified.

## Direction contract

THESIS: The profile is a live code buffer: four project lanes are the work, not a hero above generic cards.
OWN-WORLD: Projector black `#080B0A`, buffer `#0D0D0D`, phosphor green `#39FF88`, syntax magenta `#FF4FD8`, flash amber `#FFB000`, and off-white `#E8F0E9`; monospace type, scanline grid, glitch noise, and sixteen-step pattern bars. GitHub-safe linked SVG panels carry the world.
STORY: Clients and collaborators open `selected_work.ts` and immediately see four real projects. Each lane explains the work and opens a live or source destination; toolkit, activity, and contact follow in the same system.
FIRST VIEWPORT: Brand and role, three navigation buttons, a code-buffer header with an amber cursor, then four compact numbered project lanes with names, descriptions, technologies, pattern bars, and destination labels. Lane links and button rows provide the primary actions.
FORM: dealt challenger 4 of 6 in bolder re-roll 1 (`medium-native-algorave-source-floor`); seed:89712d2e982b51d0.
FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
