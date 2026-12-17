# Changelog

## v0.0.4 — Endpoint Detection, Reordering & Full-Fidelity Editing

### Added
- **Endpoint auto-detection on ingest** — the ENDPOINTS section populates every endpoint, model and field found in the pasted JSON, whether the config uses `provider` or `providers` as its top-level key
- **Reorder endpoints** — up / down buttons plus drag-and-drop on the cards; the generated JSON follows the visible row order, and the endpoints section keeps its original position in the config
- **Duplicate endpoint** — one-click clone inserted right after the original with an auto-unique key (`-copy`, `-copy-2`, …)
- **Per-model limit editing** — context / output inputs mapped to `limit.context` and `limit.output`
- **Duplicate-key warning** — endpoint key inputs sharing the same key are highlighted red

### Changed
- **Visual redesign ("Graphite & Brass")** — restrained graphite palette with a single brass accent, sage for output and clay for danger; Fraunces wordmark over IBM Plex Sans/Mono; decorative symbols and grid texture dropped in favor of dashed "stitch seam" pipeline connectors; sentence-case labels and consistent button hierarchy; light theme rebuilt as "Paper & Ink" — soft off-white surface ramp with stronger borders replacing pure white glare, plus JSON highlighting that stays legible (presentation only — no behavior changes)
- **Round-trip fidelity** — editing an ingested endpoint no longer drops its other fields (`limit`, `modelID`, `headers`, etc.); everything untouched is re-emitted exactly
- **Deletions are real** — removing an endpoint row actually removes it from the output (previously it was resurrected from the pasted base)
- **Clearer ingest errors** — parse errors are distinguished from "no endpoints section found"
- **State as single source of truth** — sessions (base config, order, model data) persist and restore via localStorage, with automatic migration of v0.0.3 saves

### Fixed
- Field values containing quotes no longer break the form fields
- JSON output still renders when the Prism CDN script fails to load

## v0.0.3 — Independent Output Panels & Auto-Wrapping

### Changed
- **Decoupled the two output boxes** — both panels now stay visible at all times instead of toggling each other off
- **Left box** shows Raw and Minified-Raw output; **right box** shows Pretty and Minified-Pretty output
- **Split shared tab state** into independent modes per box, fixing incorrect cross-highlighting when clicking tabs
- **Added per-box Copy buttons** — each panel has its own copy-to-clipboard button
- **Line wrapping** — long lines in the output panels now wrap vertically instead of forcing horizontal scrolling
