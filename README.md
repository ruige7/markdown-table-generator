# Markdown Table Generator

A single-file, dependency-free web app that builds Markdown tables visually. Open `index.html` in any modern browser — no build step, no server, no network calls.

## Features

- Edit headers and cells in a spreadsheet-like grid
- Add or remove rows and columns
- Per-column alignment (left / center / right), rendered as `:---`, `:---:`, `---:`
- Live Markdown preview as you type
- Pipe characters (`|`) inside cells are escaped automatically
- One-click copy to clipboard, or download the result as `table.md`
- "Fill sample data" button to try it out instantly
- Works offline; light/dark aware

## Usage

1. Open `index.html` in a browser.
2. Type into the header row and the body cells.
3. Use the toolbar to add/remove rows and columns, or pick an alignment per column.
4. Copy the Markdown from the preview box, or click **Download .md**.

Example output:

```markdown
| Product  | Price  | In stock |
| :---     | ---:   | :---:    |
| Notebook | $4.99  | Yes      |
| Pen      | $1.20  | Yes      |
| Backpack | $29.00 | No       |
```

## Files

- `index.html` — the whole app (HTML + CSS + JS in one file)
- `README.md` — this file

## License

MIT
