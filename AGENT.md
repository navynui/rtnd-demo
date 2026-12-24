# AGENT.md — conventions for this repo

Static demo pages on GitHub Pages. Each page is a single self-contained HTML file, no build step and no backend.

## Required when adding or renaming a page

`index.html` is the hub page: one card per page, linking to it. **Any new page must be added there.** When you create a page:

1. Add a card in `index.html` → `.cards`, using the existing markup:
   - `href` pointing at the file
   - an icon in `.icon`
   - a `<h2>` title and a `.file` line naming the file (uppercase, e.g. `SPIN.HTML`)
   - a `.desc` one-liner and a `.go` call to action
2. Link back from the new page to the hub: add `<a class="homelink" href="index.html">◈ Back to all pages / กลับหน้าหลัก</a>` inside its `<footer>`, plus the `.homelink` style rule (fx.html uses the expanded CSS form; qr.html and spin.html use the compact one-line form).
3. Update the page table in `README.md` with the new file, URL and description.

Renaming a page: update its card's `href` and `.file` line here in `index.html`, every link to it elsewhere, and the README table. Keep pages reachable at their old name only if something external still points there.

## Conventions

- Navy/gold theme via CSS variables (`--bg`, `--panel`, `--gold`, `--cyan`, `--muted`); reuse them rather than hardcoding colours.
- Bilingual EN/TH labels, matching the existing pages.
- CDN dependencies pinned to an exact version; verify the URL resolves before committing (a wrong path fails silently at runtime).
- Verify in a real browser before pushing — headless Chromium with `--remote-debugging-port` and CDP works well for interaction. Don't trust static reading alone.
- Note: `pkill -f`/`pgrep -f` patterns match the shell's own command line here, killing the shell. Track PIDs instead.