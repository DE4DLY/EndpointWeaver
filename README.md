# 🧵 Endpoint Weaver

Merge new AI endpoints into your harness JSON config without breaking existing formatting or structure. Intended only for use with Opencode configurations.

<img width="1071" height="1635" alt="merged-right-2-images" src="https://github.com/user-attachments/assets/1113a668-c216-4f75-acd7-ed89e4dbb94f" />

## Features

- **Drop-in paste** — Paste your original `.json` config and it stays intact
- **Endpoint auto-detection** — Already-populated configs are parsed fully: every endpoint, model and limit found under `provider` or `providers` becomes an editable row
- **Form-based editing** — Add or modify endpoints visually; changes merge into the pasted structure
- **Reorder endpoints** — Move endpoints up/down with buttons or drag-and-drop; the output JSON follows your layout
- **Duplicate endpoint** — Clone any endpoint as a starting point
- **Preserves all keys** — `$schema`, `auth`, top-level `models`, per-model `limit`, extra provider fields (`apiKey`, `headers`, etc.) are kept untouched
- **Real-time preview** — Output updates within ~300ms of any change
- **Dark / Light theme** — Toggle between themes globally
- **Scrollable output panels** — Review long configs easily before copying
- **Clipboard copy** — One-click export in pretty, minified, or raw formats

## How It Works

1. Paste your existing AI harness JSON into the text area
2. Providers are parsed and shown as editable endpoint rows
3. Add new endpoints or edit existing ones using the form fields
4. The output panel merges your changes **on top of** the pasted JSON — untouched providers stay as-is
5. Copy the result and drop it back into your harness

## Usage

Open `index.html` in any browser. No build step, no dependencies, no server required.

## License

See [LICENSE.md](LICENSE.md) for details.
