# NORD61

Landing page for NORD61, an independent software studio. Plain HTML, CSS and JavaScript with no build step.

- `index.html`: the whole page
- `favicon.svg`: browser tab icon
- `fonts/`: Instrument Sans, self-hosted (SIL Open Font License), with one change: the full stop is round instead of square. Replacing the file with the original brings the square one back

The page follows the visitor's light or dark setting; both sets of colours are at the top of the styles in `index.html`. It also responds to Increase Contrast and Reduce Motion.

Preview with `python3 -m http.server`, then open http://localhost:8000. The site is served by GitHub Pages from the root of the default branch (Settings → Pages → Deploy from a branch), so every push there goes live.

Still to add: a legal notice and a privacy policy. The legal entity belongs there, not on this page.
