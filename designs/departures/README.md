# Design B: "Departures" (split-flap airport board)

Prototype only; lives beside the real site, `index.html` at the root is untouched.
Live (once branch is on Pages): `/resume/designs/departures/`

- **Board**: a mechanical split-flap (Solari) board flips each job into place as a flight. Tabs re-flap it as Departures (jobs), Arrivals (certifications), Connections (projects). Optional WebAudio flap clicks, live LAX clock, reduced-motion fallback, responsive column set.
- **Boarding pass**: click a row and a pass feeds out of a printer slot; drag the perforated stub to tear it off (or Enter).
- **Baggage claim**: skills ride a self-scrolling conveyor as suitcases covered in luggage tags (pauses on hover/touch, arrow buttons).
- **Print / PDF**: `@media print` swaps the whole page for an e-ticket itinerary (letter, ~2 pages). "Print this pass" prints just the open boarding pass. "Preview the PDF itinerary" shows the print layout on screen. Sample output: `PatrickCockwell-itinerary.pdf`.
