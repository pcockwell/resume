# Spatial trace — experimental 3D resume

Live path once this branch is served: `/resume/designs/spatial-trace/`

**Idea:** the career is a distributed trace. Each role is a span, projects are child spans.
A three.js scene sits behind the page: a cursor-reactive "node pool" of cubes in the hero,
then a tunnel of year gates (2018 → 2026) with each span as a glass slab. The camera flies
to a station for whichever section is in view; the active role's span turns coral.
Clicking a skill lights up every span that used it, in 3D, in the waterfall and in the text.

## Constraints kept
- All resume text is real, semantic HTML; the canvas is `aria-hidden` decoration.
- No WebGL / three.js fails → `.no-gl`, plain page. `prefers-reduced-motion` → static frames, camera snaps.
- Render loop pauses when the tab is hidden; DPR capped at 1.75; ~1.9k instanced cubes.
- One dependency: three.js r128 UMD from cdnjs (~600 KB, cached). Fonts: Space Grotesk + Inter.

## Print / PDF plan
- `@media print` drops the canvas, veil, nav and hints, and re-orders sections with flex `order`
  so page 1 = header, summary, career-trace waterfall, skills, certs, education;
  page 2 = experience + projects. The 3D trace becomes the flat waterfall (HTML bars at true time scale).
- Skill buttons print as a dotted inline list; playful headings swap to plain ones (`.scr` / `.prt`).
- Result: `resume-spatial-trace.pdf`, US Letter, exactly 2 pages, generated headlessly:
  `page.emulateMedia({media:'print'}); page.pdf({format:'Letter', printBackground:true, preferCSSPageSize:true})`
- Next step if adopted: a GitHub Action that runs that Playwright snippet on push and commits the PDF,
  so the PDF can never drift from the site.
