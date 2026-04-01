# Repository Guidelines

## Project Structure & Module Organization
This repository is a small static web project with no build step. The main files live at the repo root:

- `index.html`: landing page and visitor data collection logic via `localStorage`
- `stats.html`: stats dashboard that reads and clears stored visit data
- `README.md`: minimal project stub, suitable for future setup notes

Keep shared browser-storage keys and related logic aligned across both HTML files. If the project grows, place reusable JavaScript in a `scripts/` directory and static media in `assets/`.

## Build, Test, and Development Commands
There is no package manager or bundler configured. Use a simple static server for local development:

- `python3 -m http.server 8000`
  Serves the repo at `http://localhost:8000`.
- `open http://localhost:8000/index.html`
  Opens the landing page in a browser.
- `open http://localhost:8000/stats.html`
  Opens the stats page for verification.

If you change storage behavior, clear browser data or use the page’s clear button before re-testing.

## Coding Style & Naming Conventions
Use 2-space indentation in HTML, CSS, and inline JavaScript, matching the existing files. Prefer simple, framework-free browser APIs and `var` for consistency with the current codebase. Use descriptive uppercase names for shared storage keys such as `LAST_VISIT_KEY`, and lower camel case for functions such as `renderVisitRecord`.

Keep styles near the page they serve unless multiple pages start sharing the same rules.

## Testing Guidelines
No automated test framework is configured yet. Validate changes manually in a browser:

- load `index.html` and confirm the page renders without console errors
- refresh and verify counters update in `stats.html`
- test the clear button and confirm `localStorage` entries are removed
- verify query parameters such as `?utm_source=test` appear in stats output

## Commit & Pull Request Guidelines
Current history uses short, simple commit messages such as `init landing page` and `first commit`. Prefer clearer imperative messages going forward, for example `Add UTM field rendering to stats page`.

For pull requests, include:

- a short summary of the user-visible change
- manual test steps and results
- screenshots for layout or styling changes
- linked issue or task reference when available
