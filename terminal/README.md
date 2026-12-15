# Terminal resume — design exploration

A CLI-flavored interactive resume (`kubectl`, `terraform`, `helm` as navigation) with a
plain "skim" view for people who just want to read, and a man-page-style print stylesheet.

Open `terminal/index.html` directly or at `/resume/terminal/` once on GitHub Pages.

## How it works
- **One data object** (`R` in the script) drives both views, so content lives in one place.
- **Terminal mode**: typed boot sequence (`neofetch` → `kubectl get jobs`), fish-style ghost
  autosuggestions (Tab / →), history (↑/↓), Ctrl+L, typo "did you mean", and *everything
  underlined is clickable*, plus tabs, chips and a quick-commands sidebar so nobody has to type.
- Commands: `neofetch`, `kubectl get jobs`, `kubectl describe job <id>`, `terraform plan`
  (skills), `helm list` (certs → Credly links), `ls projects`, `cat projects/<id>.md`,
  `cat education.yaml`, `timeline` (gantt), `contact`,
  `skim` / `man patrick`, `pdf`, `history`, `clear`, plus a couple of easter eggs (`sudo hire patrick`).
- **Skim mode** (`#skim` or `?mode=skim`): a clean paper-style resume; each section notes the
  equivalent command so the two modes feel like one product.
- Respects `prefers-reduced-motion` (no typing animation); `Esc` skips the intro.

## Print → PDF plan
`@media print` drops the terminal UI entirely and re-typesets the skim view as a
"man page" resume: `COCKWELL(1) · Career Manual · COCKWELL(1)` running header, URL footer and
`page / pages` numbering via `@page` margin boxes (Chromium 131+, Safari 18.2+; other
browsers just omit them). White background, real selectable text (ATS friendly), 2 pages US Letter.

To generate the PDF in CI rather than by hand:
```js
// node + playwright
await page.goto('.../terminal/index.html');
await page.emulateMedia({ media: 'print' });
await page.pdf({ path: 'PatrickCockwell.pdf', preferCSSPageSize: true, printBackground: true });
```
A GitHub Action could run that on every push so the PDF never drifts from the site.

## If this direction is picked
- Pre-render the skim HTML at build time (Jekyll `_data/resume.yml` or a tiny script) so
  search engines, ATS crawlers and no-JS readers get the content without running JS.
- Move data to `resume.json` (JSON Resume schema) so tailored variants are just data overlays.

## Drill-down commands (v5)

- `kubectl describe job <id>`: context, scope, clickable stack, events and related projects
- `kubectl get jobs --show-all` (earlier roles), `kubectl get jobs -n co-op`
- `kubectl get pods` / `kubectl describe pod <client>`: Freefall client engagements
- `cat projects/<id>.md`: case study with problem, approach, ASCII architecture, outcome and stack
- `terraform state show module.skills.<tool>`: where a tool was used
- `helm status <cert>`, `git log --oneline` (career changelog)
- `htop` (live, animated off-hours processes) and `crontab -l`
