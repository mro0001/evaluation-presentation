# Outline — Evaluating LLMs for Credible and Rigorous Social Science Research

**Speaker:** Dr. Michael Overton, University of Idaho
**Venue:** Center for Social Science Scholarship (CS3), UMBC
**Format:** Online presentation, ~1 hour
**Status:** Current as of 2026-04-28. Snapshot of `site/slides-evaluation.html`. *Reference document, not a build input. The HTML is the source of truth.*

**Sources:**
- `source_extracts/07_psj_cut_draft_2026_04_16.md` — PSJ cut draft
- `source_extracts/eef_problems_solutions.md` — five-problem articulations from EEF July drafts + PSJ
- `source_extracts/slide_research_findings.md` — research findings on scientific LLM use
- `source_extracts/marwa_first_principles_uncertainty.md` — Marwa briefing + TaMPER p. 12
- `source_extracts/source_notes.md` — extraneous citation detail (off-slide)
- `source_extracts/citation_url_check.md` — URL verification audit
- `source_extracts/metrology_formula_check.md` — JCGM/GUM formula verification
- `source_extracts/ppi_demo/` — real PPI demo (script, output, report) on SST-5
- `source_extracts/whale_distribution_samples.json` + `kde_curves.json` — KDE for slide 27
- `source_extracts/_widget_matrices.json` — MPNet similarity matrices for slide 26

## Visual system

University of Idaho brand:
- **Pride Gold** `#F1B300` — accents (borders, fills, rules, arrows). Not used as text.
- **Black** `#191919` — body text, structural elements.
- **Darker grey** `#595959` / `#404040` — sub-labels, footer notes (WCAG AA on white).
- **Cream** `#fff8df` — callout box backgrounds.

**Typography:** SF Pro system stack (no web-font dependency). h1 700, h2/h3/h4 600 (semibold), body 400. `.cite` class for Chicago in-text hyperlinked citations. `.slide-formula` for inline formula expressions (italic SF Pro on subtle background, NOT monospace).

**Title slide (Option A):** white background, gold left rail, headshot in gold-bordered circle on right.

**Reveal canvas:** 1600×900.

## Talk arc — 6 sections + opening + close

| § | Section | Slides | Time |
|---|---------|--------|------|
| 0 | Title + roadmap | 2 | 2 min |
| 1 | Current state & issues | 3 | 5 min |
| 2 | Theory: classical → metrology | 3 | 6 min |
| | *Transition: What gets evaluated, and how* | 1 | 1 min |
| 3 | Evaluation Protocol | 5 | 8 min |
| 4 | Criteria overview | 2 | 3 min |
| 5 | Criteria & metrics (with examples) | 11 | 18 min |
| 6 | Conclusion | 2 | 4 min |
| | **Total** | **29** | **~47 min** |

## Authoring conventions

- One concept per slide. `.slide-kicker` + `<h2>` + short body.
- No em dashes in slide text. Use commas, periods, or "and."
- HQ2 case results woven inline into §5 criteria slides.
- Interactive widgets: §1 (slide 4), §1 (slide 5), §5 (slides 26, 27).

---

## §0 — Title + Roadmap (2 slides)

### Slide 1 — Title (Option A)
- Gold accent stripe on left rail; headshot in gold-bordered circle on right
- Kicker: Center for Social Science Scholarship · UMBC
- Title: Evaluating LLMs for Credible and Rigorous Social Science Research
- Speaker block + headshot from `img/overton-headshot.jpg`

### Slide 2 — Roadmap (Six beats)
- 6-card preview-flow (Current state & issues, Theory, Protocol, Criteria overview, Criteria & metrics, Conclusion)

---

## §1 — Current state & issues (5 min, 3 slides)

### Slide 3 — Research findings: scientists are using LLMs at scale
- Title: Scientists are already using LLMs at scale, and the evaluation has not caught up
- **Headline stat (cream callout, gold rules):**
  - Title-card: "AI tool use"
  - Body: 57% in 2024 → 84% in 2025
  - Citation: hyperlinked `(Wiley 2025)`
- **3-card grid (Chicago in-text hyperlinked citations):**
  - Impact is real — 3.02× more papers / 4.84× more citations · `(Hao et al. 2026)`
  - Evaluation is not — Only 5% of clinical AI studies use real clinical data · `(Stanford AI Index 2026)`
  - The gate is breaking — 21% of ICLR 2026 reviews fully AI-generated / fabricated paper acceptance >80% · `(Naddaf 2025)` · `(Jiang et al. 2025)`

### Slide 4 — What scientists are doing with LLMs (Input → LLM → Output interactive)
- 4 clickable use-case tabs: Classification / Extraction / Qualitative coding / Synthetic data
- **Task** line above the I/O flow (e.g., "Is this tweet toxic? Return true or false with a label.")
- 3-box flow: Input → LLM (static brain icon) → Output. Content swaps with 120ms fade.

### Slide 5 — The Current LLM Evaluation Landscape (click-to-reveal)
- 5 cards, each titled with a single noun phrase; click expands to show issue framing + body:
  1. **Natural Language Generation Metrics** — *Built for engineering, not science*
  2. **Leaderboards** — *Generic rankings hide task-specific failure*
  3. **Psychometric Methods** — *Designed for human bias, not LLM behavior*
  4. **Human Alignment** — *Humans are not ground truth*
  5. **Accuracy** — *Crowds out other criteria*

---

## §2 — Theory: classical → metrology (6 min, 3 slides)

### Slide 6 — Two defaults that miss
- Title: Neither "tool" nor "person" captures what an LLM does
- Lead question: What does scientific, rigorous use of an LLM require?
- 2-card body: LLM as computer tool / LLM as person, with what each "misses"
- Centered closing line: "Both defaults import assumptions the model violates."

### Slide 7 — From classical measurement to metrology
- Title: From classical measurement to metrology
- 2-card frames: Classical (`observed = true score + error`, with Lord & Novick 1968 cite) / Metrological (`measurement result = best estimate ± uncertainty`, with hyperlinked JCGM 100:2008 GUM §6.2.1 cite)
- 2-card analogy: Thermometer (`thermal energy → number`) / LLM (`document → classification, score, or extraction`)
- "Treat the LLM as a measurement instrument."
- **Vocabulary swap row at bottom:** validity → accuracy · reliability → precision · error → uncertainty
- *Slide-formula CSS keeps formula expressions in italic SF Pro — no monospace mismatch.*

### Slide 8 — TRANSITION (between §2 and §3)
- Kicker: "From foundation to practice"
- Title: What gets evaluated, and how
- 2-card layout:
  - **What gets evaluated** → Evaluation Protocol (TaMPER, decisions, response formats, SBP, PPI)
  - **How it gets evaluated** → Criteria & Metrics (Compliance, Accuracy, Precision, embeddings, judges)

---

## §3 — Evaluation Protocol: TaMPER + 2 Response Formats (8 min, 5 slides)

### Slide 9 — The TaMPER framework
- 5-card grid (T, M, P with gold border; E, R with black border)
- Each card: single-letter glyph + name + one-line description
- Pull quote: "Transparency without evaluation cannot tell us if outputs are trustworthy. Evaluation without transparency cannot be replicated. The framework binds them."
- **Auto-animate:** `data-id="card-{T,M,P,E,R}"` shared with slide 10. Cards animate into their new positions on slide transition.

### Slide 10 — Three decisions, two actions
- Title `data-id="tamper-title"` auto-animates from "The TaMPER framework"
- 3 cards top (Decision points): Task / Model / Prompt — gold borders
- 2 cards bottom (Actions): Evaluation / Reporting — black borders
- Same card data-ids as slide 9, so cards smoothly animate from grid into split layout

### Slide 11 — Two response formats, two evaluation paths
- Concrete tweet example in cream callout (`@hammyp703 ... Fake news try again loser`)
- 2-card comparison: Direct response (`True`) → C/A/P metrics · Explanation → LLM-as-judge / embeddings

### Slide 12 — Sample → Benchmark → Population
- Three-stage horizontal flow with gold arrows
- Sample (hand-coded) → Benchmark (compliance, accuracy, precision) → Population (compare to benchmarks)
- Footer note: "A structured answer to: how much do I need to hand-code?"
- Hyperlinked PPI cross-reference: *"For practical implementation, [Prediction-Powered Inference](https://doi.org/10.1126/science.adi6000) offers actionable guidance."*

### Slide 13 — PPI: combining hand-coded and LLM-coded data (real worked example)
- Title: Prediction-Powered Inference: combining hand-coded and LLM-coded data
- Sub-note: "Worked example: SST-5 sentiment, mean human rating on a 0–4 scale. Total n = 2,210, predicted by qwen3.5-122b."
- **Three labeled rows, each with abstract + real-data callout in gold-rule cream box:**
  - **Setup** — n_labeled = 200 · n_unlabeled = 2,010 (LLM-only)
  - **Estimator** — Mini-table: PPI++ point 2.055 (winner, bold black); Naive 200-only 2.160 (italic grey); Truth 2.053
  - **Guarantee** — Mini-table: PPI++ 95% CI [1.954, 2.156] width 0.202 (winner); Naive [1.975, 2.345] width 0.369. Bottom takeaway: **45.3% width reduction with the same 200 labels.**
- Citation banner: Angelopoulos et al. 2023, *Science* 382(6671), 669–674.

---

## §4 — Evaluation Criteria (overview) (3 min, 2 slides)

### Slide 14 — The minimum floor
- Title: The minimum floor: Compliance → Accuracy → Precision
- Horizontal `.crit-flow` with three black step-cards and gold arrows; gating notes between steps
- Closing line: "Logically dependent. Establish each before the next."

### Slide 15 — Quality is the second-order criterion above the floor
- Title: Quality is the second-order criterion above the floor
- **Quality taxonomy** in a grey-bordered container with 5-column nested grid:
  - **Linguistic:** Fluency · Coherence
  - **Reasoning:** Entailment · Plausibility · Faithfulness
  - **Context:** Factuality · Faithfulness · Relevance
  - **Specificity:** High-information · Generic
  - **Compliance:** Structural · Task
- Gold upward arrow with "presupposes"
- Bottom: gold-bordered cream-background card with three black pill-buttons (Compliance → Accuracy → Precision)
- Footer note: "Quality dimensions are important, but they presuppose a system that is compliant, accurate, and precise."

---

## §5 — Criteria & Metrics (with examples) (18 min, 11 slides)

### Slide 16 — Compliance
- 3-card grid (What it measures / Metrics / Proactive: structured outputs)
- HQ2 callout: ~100% across all 4 models × 2 prompts

### Slide 17 — Accuracy
- 2-card grid (What it measures / Per-output metrics)
- Footer note about needing statistical-difference tests next

### Slide 18 — Statistical-difference tests + HQ2 accuracy
- 2-card grid (Tests: McNemar, K-S, Mann-Whitney, Wasserstein, Welch's t / HQ2 case: revised > established for 3 of 4 models, GPT OSS exception χ²=153.0 p>0.05)
- Pull line: "When accuracy differences are noise, the framework directs you to the next criterion, not to guessing."

### Slide 19 — Precision
- 2-card grid (What it measures / Metrics: agreement, SD, ICC, Krippendorff's α)
- HQ2 callout: Command A established α=0.71/86.97% vs. revised α=0.95/98.01%

### Slide 20 — When the output is text
- Pedagogical sentence-pair table ("I love my wife"…)
- Closing line: "Embeddings capture meaning, not shared words."

### Slide 21 — Three tiers of embedding analysis
- 3-card grid: Consistency / Conditioning (KRR conditional cosine, KL/JS) / Class structure (silhouette, centroid separation)
- Footer note about parallel research line at Idaho

### Slide 22 — INTERACTIVE: Pairwise sentence similarity
- `#emb-widget` — 6 policy/survey-themed sentences
- Real `all-mpnet-base-v2` cosine values + Jaccard on content words
- Click any two to compare; toggle cosine ↔ Jaccard heatmap

### Slide 23 — INTERACTIVE: Distribution shift
- `#dist-widget` — 4 HQ2 models, KDE density curves rendered as SVG, Set1 palette
- Toggle: Method comparison (Raw vs KRR-conditional) ↔ Prompt comparison (Established vs Revised)

### Slide 24 — LLM-as-judge: parallel research line
- 5-card grid (Panels > single judges; Rationale before score; 0–5 scale optimal; Rubrics > role prompts; Reasoning models outperform)
- Title: "The judge itself is an instrument needing validation"

### Slide 25 — Beyond accuracy: distributional shape
- 2-card grid with HHI + entropy tables (Toxicity / Sentiment) comparing humans vs LLM ranges
- Pull line: "Two instruments can reach the same accuracy and produce measurements with entirely different distributional shapes."

### Slide 26 — Defensible selection recap
- 3-card grid (Choose with statistical evidence / Report selection rationale / Detect when differences are noise)
- Closing line: "The framework does not choose for you. It lets you defend the choice."

---

## §6 — Conclusion (4 min, 2 slides)

### Slide 27 — The next chapter (frontier)
- Title: The infrastructure for valid CIs at scale is being built right now
- 3-item ordered list: Uncertainty quantification (PPI/PPI++) / Calibration & robustness at scale (HELM, IRT) / Shared evaluation commons (tinyBenchmarks, open judge models)

### Slide 28 — Monday morning takeaway
- 3 numbered takeaway-cards
- Closing line: "The infrastructure for rigorous, scalable LLM-assisted social science is being built right now."

---

## Resolution log — MO critiques addressed (2026-04-28, second pass)

| Topic | Critique | Resolution |
|-------|----------|------------|
| Typography (global) | Inconsistent font, body text appearing bolded, not professional | SF Pro system stack; standardized weights (h1 700, h2/h3/h4 600, body 400); removed `font-weight: 700` from `.stat`; new `.cite` class |
| Slide 3 | Headline stat reformat; Chicago hyperlinks; two-point cards on separate lines; extraneous detail off-slide | Headline title "AI tool use" + body "57% in 2024 → 84% in 2025"; all citations now `.cite` hyperlinks; cards 1 & 3 split into separate lines; details moved to `source_extracts/source_notes.md` |
| Slide 4 | Show task description per use case | Added cream "Task" callout above I/O flow; updates per active tab |
| Slide 5 | Punchier title; single-noun card titles; click-to-reveal | "The Current LLM Evaluation Landscape" + 5 click-to-expand cards with issue framing as italic subtitle |
| Slide 6 (transition) | Delete | Deleted |
| Slide 7 (classical measurement) | Integrate into slide 10 then delete | Merged into "From classical measurement to metrology" slide |
| Slide 8 | Center pull line; remove citations | Pull line centered; citations removed |
| Slide 9 + 10 | Merge | Merged into "From classical measurement to metrology" |
| Slide 11 | Delete (uncertainty 3 cards) | Deleted |
| Slide 12 | Remove quote/source | Vocab swap folded onto metrology slide as one-line bottom row; standalone slide deleted |
| URLs (slide 3) | Verify; fix broken | (Wiley 2025) URL fixed (was 404); (Jiang et al. 2025) URL added (arXiv:2510.18003); other 3 verified |
| Metrology formula | Verify accuracy | Confirmed against JCGM 100:2008 GUM §6.2.1 (Y = y ± U); citation added; classical formula confirmed against Lord & Novick 1968 |
| Metrology slide font | Strange/different from other cards | Replaced inline monospace with `.slide-formula` class (SF Pro italic) |
| §3 transition | Add framing slide before §3 | "What gets evaluated, and how" 2-card slide added |
| Slide 13 → 14 (TaMPER) | Animate cards into new slots | `data-auto-animate` on both sections; matching `data-id="card-{T,M,P,E,R}"` on cards |
| Slide 16 (SBP) | Add PPI reference with hyperlink | Footer hyperlink to Angelopoulos 2023 *Science* DOI |
| Slide 17 (PPI) | Run real PPI example with sentiment data | PPI demo agent: SST-5 n=2,210, qwen3.5-122b, n_labeled=200. PPI++ CI [1.954, 2.156] width 0.202 vs naive width 0.369. **45.3% width reduction.** Numbers integrated across Setup / Estimator / Guarantee rows as gold-rule callouts. Estimator and Guarantee use mini-tables (right-aligned `tabular-nums`) for readability |
| Slide 19 (Quality taxonomy) | Replace generic 7-badge list with TaMPER Quality taxonomy | 5-column nested grid: Linguistic (Fluency, Coherence) / Reasoning (Entailment, Plausibility, Faithfulness) / Context (Factuality, Faithfulness, Relevance) / Specificity (High-information, Generic) / Compliance (Structural, Task) |

Net structural change: 32 → **28 slides**.

---

## Source-of-truth note

This document is a *snapshot* of the HTML deck. Edits here do not propagate. To change the deck, edit `site/slides-evaluation.html` directly.
