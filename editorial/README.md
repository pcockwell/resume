# Platform — Issue Nº 08 (editorial design study)

An exploration of the résumé as one issue of a print magazine. Open `index.html` directly; no build step.

**Screen:** fitted masthead, halftone cover numeral (canvas, pointer acts as a loupe), contents page,
alternating feature spreads with scroll-driven parallax numerals, a pinned sideways "field notes" gallery,
and a back-of-book index whose page references are computed from the copy. Selecting an index term
(or any underlined tool in the text) highlights every mention and lets you step through them.
Light/dark via `prefers-color-scheme`; motion off under `prefers-reduced-motion`.

**Print:** `@media print` reflows the issue into a 2-page US Letter "reprint" (`Platform-Issue08-print.pdf`),
using CSS paged-media margin boxes (`@top-left`, `@bottom-right` with `counter(page)`/`counter(pages)`)
for running heads and folios. Chrome/Edge 131+ render the margin boxes; Safari/Firefox fall back to plain margins.
Regenerate headlessly with Playwright: `page.emulateMedia({media:'print'})` then `page.pdf({preferCSSPageSize:true, printBackground:true})`.

Headlines/decks are editorial mock-ups; the facts come from the current résumé.
