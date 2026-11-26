# MasterThesis

*The Stochastic Integral and the Chain Rule — An intuitive view of Itô calculus*
(notes on Karatzas & Shreve, *Brownian Motion and Stochastic Calculus*).

**Latest PDF:** [main.pdf](https://github.com/erichayrapetyanart-art/MasterThesis/blob/pdf/main.pdf)
— rebuilt automatically from the last push to `main`.

**Sources:** the literature used in the notes is on the
[`sources` branch](https://github.com/erichayrapetyanart-art/MasterThesis/tree/sources)
(for personal use only; keep the repository private).

## Layout

| Path | Contents |
|---|---|
| `main.tex` | Title page, table of contents, `\input` of the chapters, bibliography |
| `preamble.tex` | Packages, theorem environments, notation macros (shared with `scratch.tex`) |
| `chapters/` | One file per section: 01 motivation, 02 processes, 03 Brownian motion, 04 Riemann sums → Itô integral, 05 square-integrable martingales, 06 Itô integral, 07 Itô formula, 08 Langevin, A technical remarks |
| `scratch.tex` | Separate whiteboard document (explanations, draft versions of planned changes); not part of the notes |
| `drafts/` | Material set aside (not compiled) and `revision-list.md`, the list of review items |
| `AGENTIC-FLOW.md` | How the notes are edited with five linked Claude Code sessions (Planner, Worker, Checker, Explainer, Scratch), and how to set them up again |

## Build

```
latexmk -pdf main.tex      # the notes
latexmk -pdf scratch.tex   # the whiteboard; build main first (it reads main.aux)
```
