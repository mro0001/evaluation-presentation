# Evaluating LLMs for Credible and Rigorous Social Science Research

Slide deck for an online presentation at the **Center for Social Science Scholarship (CS3), University of Maryland, Baltimore County**.

**Speaker:** Dr. Michael Overton, Associate Professor of Political Science and Public Administration, University of Idaho.

## Local preview

```bash
python3 -m http.server 4173 -d site
```

Then open <http://127.0.0.1:4173/slides-evaluation.html>.

Reveal.js controls: arrow keys to navigate, `f` for fullscreen, `s` for speaker view, `o` for overview, `?` for the full keymap.

## Files

```
site/
  README.md                      this file
  slides-evaluation.html         the deck (Reveal.js)
  slides-evaluation-outline.md   authoring outline (edit this first, then HTML)
  slides.css                     slide theme + layout primitives
  slides-interactive.js          widget library (vanilla JS, auto-binds on class hooks)
  reveal/dist/                   vendored Reveal.js distribution
    reveal.css
    reveal.js
    theme/white.css
```

## Attribution

The technical scaffolding (`slides.css`, `slides-interactive.js`, the Reveal.js distribution layout) is lifted from [`ui-insight/REACHWorkshop2026`](https://github.com/ui-insight/REACHWorkshop2026), the companion site for the AI4RA workshop at REACH 2026 (Wiggins, Layman, Robison; UI Insight / University of Idaho). Reused here with attribution. The substance of this deck (content, examples, argument) is original.

Reveal.js is © Hakim El Hattab and contributors, MIT license.
