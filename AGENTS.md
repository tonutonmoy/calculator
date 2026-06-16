# AGENTS.md

## Cursor Cloud specific instructions

This is a zero-dependency, static client-side **Calculator** web app (`index.html`, `calculator.js`, vendored Bootstrap in `bootstrap/`). There is no package manager, build step, backend, or database.

### Running

- Serve the static files from the repo root and open the page in a browser:
  - `python3 -m http.server 8000` then visit `http://localhost:8000/`.
- The app can also be opened directly via `file:///workspace/index.html`, but serving over HTTP is preferred for consistent asset loading.
- There is **no hot reload**; refresh the browser after editing files.

### Lint / Test / Build

- No linter, test framework, or build tooling is configured. Validate changes manually in the browser.

### Notes

- Calculator evaluation uses JavaScript `eval()` on the input string in `calculator.js` (`outputFunction`). Buttons are handled via a single click listener on `#section`.
