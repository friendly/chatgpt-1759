# ChatGPT, 1759 Edition

![Page 63 of Migneret's 1759 pamphlet: the Oracle's two look-up tables.](images/Migneret-p63.png)

This repo holds the source and companion material for **"ChatGPT, édition 1759,"** a tribute to
Antoine de Falguerolles (1946–2023), built around a 1759 pamphlet by Pierre-Jean Migneret that
describes a "verse factory": a working oracle machine built from nothing but a letter table,
arithmetic, and a look-up table — and how closely its mechanism maps onto a modern LLM's.

- **Original version**: published as a blog post at
  [friendly.github.io/blog/posts/2026-08-chatgpt-1759](https://friendly.github.io/blog/posts/2026-08-chatgpt-1759/)
- **This repo**: the Quarto source for a *chronique* adapted for *Statistique et Société*, along
  with `oracle.R`, the R implementation of Migneret's Oracle that the chronique links to here
  instead of reprinting inline.

## Contents

- `chronique.qmd` — Quarto source for the chronique, as submitted (references listed at the end,
  per the journal's choice); `build.py` renders it to `chronique_bibliography.docx`.
- **[`Annex.md`](Annex.md)** — *Migneret's Oracle in R*, a companion document that runs
  `R/oracle.R` and shows what it does (the two examples from the pamphlet, the 54 words the Oracle
  can say, and how the design was found by implementing it), without reprinting the program
  itself. Start here. Also as [`Annex.pdf`](Annex.pdf) and `Annex.docx`; the source is `Annex.qmd`.
  Not submitted to the journal: the editors chose a link to this repository instead of an annex.
- `R/` — the standalone, runnable implementation
  - `oracle.R` — Migneret's six-step procedure, base R (~220 lines)
  - `oracle-tests.R` — 40 checks against the worked examples printed in the pamphlet
  - `oracle-modern.R` — the Oracle asked four modern nine-word questions
  - `OracleR-design.md` — design notes: decisions, open questions, what implementing it revealed
- `images/` — figures used in the chronique and annex
- `migneret_1759.pdf` — Migneret's 1759 pamphlet, from the IRIS-LILLIAD (Université de Lille)
  scans, transcribed to LaTeX with loving care for the style of Migneret's original by an anonymous
  reviewer, with much gratitude. The chronique's reference to the pamphlet links here.
- `references.yaml`, `references.bib` — bibliography data
- `assets/` — `apa7.csl`, the citation style
- `reference.docx` — Word style sheet used when rendering to `.docx`, built by
  `python/make_reference.py`
- `python/` — one-off generator scripts, not part of the build: `make_reference.py` (rebuilds
  `reference.docx`). Run from the repo root, e.g. `python python/make_reference.py`.

## Running the R code

The scripts need only base R. Work from the repository's top folder (in RStudio, open
`chatgpt-1759.Rproj`), then:

```r
source("R/oracle.R", encoding = "UTF-8")
Oracle("Celui que j'aime deviendra-t-il cette année mon époux ?")

source("R/oracle-tests.R")    # the 40 checks against the pamphlet
source("R/oracle-modern.R")   # four modern questions
```

From a terminal, `Rscript R/oracle-tests.R` and `Rscript R/oracle-modern.R` work from any folder.

## Rebuilding the chronique

```
python build.py          # chronique_bibliography.docx, Annex.docx and Annex.md
python build.py --pdf    # also export PDFs through Word (Annex.pdf is kept in the repo)
```

## License

Code under the MIT License; text under CC BY 4.0. The pamphlet transcription and the images of the
pamphlet are not covered. See [`LICENSE`](LICENSE).
