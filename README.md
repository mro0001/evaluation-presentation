# Evaluating LLMs for Credible and Rigorous Social Science Research

Reveal.js slide deck for an online presentation at the **Center for Social Science Scholarship (CS3), University of Maryland, Baltimore County**.

**Speaker:** Dr. Michael Overton — Associate Professor of Political Science and Public Administration, University of Idaho.

## View live

The deck is published via GitHub Pages and runs entirely in the browser:

**<https://mro0001.github.io/evaluation-presentation/slides-evaluation.html>**

Use the arrow keys (or click the on-screen controls) to navigate. Press `f` for fullscreen, `o` for slide overview, `?` for the full keymap.

## Run locally

```bash
git clone https://github.com/mro0001/evaluation-presentation.git
cd evaluation-presentation
python3 -m http.server 4173 -d docs
```

Then open <http://127.0.0.1:4173/slides-evaluation.html>.

`fetch()` calls inside the deck (interactive widgets that load JSON data) require an HTTP server — opening `slides-evaluation.html` directly via `file://` will not work.

## Print to PDF

Append `?print-pdf` to any slide URL and use the browser's print dialog (`Cmd-P`) to export a static PDF handout. Reveal.js renders one slide per page in this mode.

## Contact

- Website: <https://michaeloverton.net>
- Email: <moverton@uidaho.edu>
- GitHub: <https://github.com/mro0001>

## Attribution

The technical scaffolding (`slides.css`, `slides-interactive.js`, vendored Reveal.js distribution) is lifted from [`ui-insight/REACHWorkshop2026`](https://github.com/ui-insight/REACHWorkshop2026) (Wiggins, Layman, Robison — UI Insight, University of Idaho). Reused with attribution. The substance of this deck — content, examples, and argument — is original.

Reveal.js is © Hakim El Hattab and contributors, MIT license.
