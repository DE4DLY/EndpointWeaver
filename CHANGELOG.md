# Changelog

## v0.0.3 — Independent Output Panels & Auto-Wrapping

### Changed
- **Decoupled the two output boxes** — both panels now stay visible at all times instead of toggling each other off
- **Left box** shows Raw and Minified-Raw output; **right box** shows Pretty and Minified-Pretty output
- **Split shared tab state** into independent modes per box, fixing incorrect cross-highlighting when clicking tabs
- **Added per-box Copy buttons** — each panel has its own copy-to-clipboard button
- **Line wrapping** — long lines in the output panels now wrap vertically instead of forcing horizontal scrolling
