---
version: 1
slug: "readme-md"
primary_target: "README.md"
related_targets: []
---

# GitHub profile landing page

Scope: replace the Source Stage visual world of `README.md` with an open museum catalog. Display only “Eyad”; never display “Eyad Aldaoud” or “EYAD_ALDAOUD”. GitHub usernames and URLs remain unchanged.
Visitor mode: Experience. Audience: clients and collaborators. Job: open the real projects directly and reach contact. The four projects lead; Eyad’s introduction is minimal.
Proof: the four existing projects, their full descriptions, technologies, and actual destinations; no invented metrics, screenshots, or claims.
Constraints: GitHub Markdown strips custom CSS, font colors, and table backgrounds, and GitHub keeps multi-cell table rows side-by-side on phones. SVG-as-image also blocks external font fetches, so Archivo is embedded as a data URI in every panel. Use full-width linked SVG panels with meaningful alt text and real HTML links; each project spread carries its own two-page geometry internally. Use only projects and contact: toolkit and GitHub activity are removed. Keep the page light, spacious, and phone-readable with few panels and no terminal aesthetic.
Chosen direction: Museum Catalog, the top-ranked grounded candidate and the user’s pick. Memorable moment: an open catalog where each project becomes a full-width plate-and-wall-label spread.
Unresolved: none before implementation; final rendered GitHub behavior must be verified.

## Direction contract

THESIS: The profile is an open museum catalog: four real projects lead as gallery plates and wall labels, not a terminal or a card grid.
OWN-WORLD: Gallery white `#F7F5EF`, pure white `#FFFFFF`, ink `#1F2933`, dark cobalt `#1D4ED8`, and stone `#D8D2C4`; Archivo sans embedded in every SVG, square pages, crisp 1–2px ink borders, no shadows or gradients. GitHub-safe linked SVG panels carry the world.
STORY: Clients and collaborators open a catalog, see Eyad once, explore four full-width project spreads with direct links, then reach portfolio and repository contact links.
FIRST VIEWPORT: A full-width catalog header carries Eyad, the role, “Selected work in four plates,” and “Project plates.” Below, four full-width project spreads each pair a geometric plate on the left with a wall label on the right and a direct link; QuantaLab also has a source button. Contact buttons and the closing tagline follow.
FORM: own top-ranked grounded candidate 1 of 7, chosen as IMPECCABLE’S PICK; seed:3285fe903d25ed1c.
FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance
