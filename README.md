# NORD61

Landing page for NORD61, an independent software studio. Plain HTML, CSS and JavaScript with no build step.

- `index.html`: the whole page
- `favicon.svg`: browser tab icon
- `products/`: icons and screenshots of the products (Limni's come from the limniapp-public repository)
- `fonts/`: Instrument Sans, self-hosted (SIL Open Font License), with one change: the full stop is round instead of square. Replacing the file with the original brings the square one back

Preview with `python3 -m http.server`, then open http://localhost:8000. To deploy, upload the folder to any static host.

Before going live, confirm that the `hello@nord61.studio` mailbox exists, and add a legal notice and privacy policy. The legal entity belongs there, not on this page.
