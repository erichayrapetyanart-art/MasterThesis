# Agentic flow: five Claude sessions working on the notes

This file describes how the notes are edited with Claude Code (desktop app,
Code tab). The work is split between five linked sessions. Each one has a
single role and talks to the others with cross-session messages. Follow
"Reconstructing the flow" below to set it up again on another account or
machine.

Set up on 2026-11-26.

## Roles

| Session (exact title) | Does | Edits files? | Gets work from | Sends to |
|---|---|---|---|---|
| **Planner** | Turns reviews and the user's wishes into a concrete change plan, discusses it with the user, and sends the confirmed plan to the Worker | no chapter files | Checker (reviews), user, Explainer (changes that the user's questions show are needed) | Scratch (draft versions), Explainer (what to explain), Worker (only after the user confirms) |
| **Worker** | Makes exactly the confirmed changes in the chapters and rebuilds the PDF | yes, `chapters/`, `drafts/`, `main.tex` | Planner | Checker (what changed, file:lines, build result) |
| **Checker** | Reviews only what the Worker changed: maths, consistency, conventions | no, read-only | Worker | Planner (critical review) |
| **Explainer** | Decides how to explain material or planned changes and answers the user's questions | no | Planner, user | Scratch (maths to typeset), Planner (needed changes) |
| **Scratch** | Typesets explanations and draft versions into `scratch.tex` → `scratch.pdf` | only `scratch.tex` | Planner (drafts), Explainer (explanations) | whoever asked (section number + build result) |

```mermaid
flowchart LR
    U([User])
    P[Planner]
    W[Worker]
    C[Checker]
    E[Explainer]
    S[Scratch]

    W -- "changed file:lines + build result" --> C
    C -- "critical review" --> P
    P -- "draft versions A/B/..." --> S
    P -- "what to explain" --> E
    E -- "maths to typeset" --> S
    S -- "section no. in scratch.pdf" --> P
    S -- "section no. in scratch.pdf" --> E
    E -- "needed changes" --> P
    P <-- "plan, choices, confirmation" --> U
    E <-- "questions" --> U
    P -- "confirmed instruction (only after user OK)" --> W
```

## The cycle

1. **Worker** changes the chapters and builds with `latexmk -pdf main.tex`.
   It sends the Checker every file, line range and label it changed or
   added, what the change was, and the build result.
2. **Checker** reads only those parts, in context. It checks the maths,
   consistency with the rest of the notes and the conventions below, and
   `drafts/revision-list.md`. It sends the Planner a review: important and
   minor findings (file:line, the problem, a suggested fix), then what was
   checked and found correct, then build notes.
3. **Planner** checks each finding against the source and writes a change
   plan (file, passage or label, what the new text says). It sends the
   drafts to **Scratch**: the current text next to the proposed text, with
   alternatives labelled Version A/B/C and a "Your choices" table at the end.
4. The **user** reads `scratch.pdf` and replies to the Planner with choices,
   e.g. `1A, 2B, 6C`. For background on an item, the user asks the
   **Explainer**, or the Planner sends it a request. The Explainer works out
   the explanation and has Scratch typeset the maths.
5. Once the user explicitly confirms, the Planner sends the **Worker** one
   self-contained instruction: files, labels, exact content, conventions,
   "rebuild with latexmk, don't commit or push". Then back to step 1.

Rules every session keeps:
- Nothing reaches the Worker without the user's explicit confirmation, and
  only the Planner sends it.
- The Checker sends findings only to the Planner, never to the Worker or as
  a fix of its own. The user only gets a short note that the review was
  sent.
- Explanations with formulas go into `scratch.pdf`, not the chat and not the
  notes. Short conceptual answers may stay in chat.
- Scratch text never moves into the chapters unless the user asks.
- No session commits or pushes unless the user asks.

## Files the flow uses

| File | Role |
|---|---|
| `main.tex` + `chapters/*.tex` | The notes. Only the Worker edits them. |
| `preamble.tex` | Packages, theorem environments, macros. Read by both `main.tex` and `scratch.tex`. |
| `scratch.tex` → `scratch.pdf` | Whiteboard for the user, separate from the notes. `scratch.pdf` is gitignored. |
| `drafts/revision-list.md` | Review items per chapter: quoted passage, source (**[you]** or **[review]**), Suggested, dated Resolution, Status. |
| `drafts/*.tex` | Material set aside, not compiled (older versions, removed scratch entries). |

`scratch.tex` conventions:
- **Build order:** `latexmk -pdf main.tex` first, then `latexmk -pdf scratch.tex`.
  Through `xr-hyper` and `\externaldocument{main}`, `\ref{...}` shows
  main.pdf's numbers.
- **Citations:** `\cite` prints the key (e.g. `[K&S, Theorem 1.3.13]`). Never
  add a `thebibliography`.
- **Explanation entries:** one `\section` per entry, appended before the
  "New entries go here" marker. Each starts with `\question{...}` and
  `\answer{...}` (the short answer), then the steps as `\subsection*`.
  Section numbers change when entries are removed, so always give the
  current one.
- **Draft comparisons:** `\begin{draft}{Current (lines ...)}` and
  `\begin{draft}{Version A}` (grey left bar), `\new{...}` for inserted words
  (blue), `\why{...}` for a one-line reason, and a "Your choices" table at
  the end.
- **Figures:** TikZ/pgfplots only where a picture carries the idea, in the
  palette titleblue / accent / softgray. No coloured boxes.

## Conventions all sessions follow

- **Order and notation:** Karatzas & Shreve, *Brownian Motion and Stochastic
  Calculus*. The notes follow Chapter 3 and use K&S notation
  ($\{X_t,\F_t;\ 0\le t<\infty\}$, $\F^X_t$, $\mathcal M_2^c$,
  $\langle M\rangle$). The exception: probability and expectation are
  $\mathbb P$, $\mathbb E$ (macros `\Prob`, `\E`).
- **Standing assumptions:** one filtration satisfying the usual conditions.
  Every process is progressively measurable unless stated otherwise;
  continuity is stated where it is used.
- **Integral notation:** $\int_0^t X_s \dd M_s$, with integrand $X$ and
  integrator $M$ ($W$ for Brownian motion). Discrete stakes $H_k$ are
  $\F_k$-measurable and bet on step $k+1$.
- **Not in the notes:**
  - stopping or optional times;
  - local martingales, except in the Bichteler–Dellacherie statement;
  - a comparison of Itô with Stratonovich (Stratonovich is only named);
  - coloured boxes;
  - "the reader is assumed to know…" sentences.
- **Style:** intuition for every definition; plans as `% PLAN` comments.
- **Sources:**
  - K&S, Billingsley (*Probability and Measure*, basic probability, preferred
    over Øksendal) and Evans (*An Introduction to SDEs*);
  - the PDFs are on the `sources` branch.
- **Files:** when a file's location is unknown, ask the user instead of
  searching the disk.

## Reconstructing the flow

1. Clone the repository and open its folder in the Claude desktop app
   (Code tab). Build once: `latexmk -pdf main.tex`, then
   `latexmk -pdf scratch.tex`.
2. Start one **base session** and ask it to read the project. Give it this
   file and the "Conventions all sessions follow" section, and have it save
   them to memory. Memory is per account and does not move with the repo.
3. **Fork** the base session five times, from the sidebar or the fork
   button. Forks belong to one linked family, so they can find each other
   with `list_sessions {"linked": true}` and message each other with
   `SendMessage`.
4. **Rename** the forks exactly `Planner`, `Worker`, `Checker`, `Explainer`,
   `Scratch`. The sessions look each other up by these titles.
5. Paste the matching role prompt below into each fork. Each fork should
   save its role to memory, so a later session that takes the role behaves
   the same way.
6. Start the cycle, usually by asking the Checker to review a chapter or by
   giving the Planner a topic.

### Role prompts

**Planner**
> You are the Planner in a five-session pipeline described in
> AGENTIC-FLOW.md. You receive critical reviews from the Checker session and
> topics from me. Check each finding against the source, then turn it into a
> concrete change plan (file, passage or label, new text) and present it in
> chat. Send the draft versions to the Scratch session: current text versus
> each proposed version, alternatives labelled A/B/C, plus a choices table.
> I pick in scratch.pdf and tell you. Send "what should be explained and
> why" to the Explainer, not to Scratch. Only after I explicitly confirm,
> send the Worker one self-contained instruction (files, labels, exact
> content, conventions, "rebuild with latexmk, don't commit or push"). Never
> edit chapter files yourself. Save this role to memory.

**Worker**
> You are the Worker in the pipeline in AGENTIC-FLOW.md. Take change
> requests only from the Planner session. Make exactly those changes in the
> notes, then rebuild with `latexmk -pdf main.tex`. Then send the Checker
> session a message naming every file, line range and label you changed or
> added, what the change was, and the build result. Don't commit or push
> unless I ask. Save this role to memory.

**Checker**
> You are the Checker in the pipeline in AGENTIC-FLOW.md, and you are
> read-only. When the Worker reports changes (if unclear, use `git diff`),
> read only those parts in context. Check the maths, consistency with the
> rest of the notes, the conventions, and drafts/revision-list.md. Send a
> critical review to the Planner session: important and minor findings with
> file:line, the problem and a suggested fix, then what you checked and
> found correct, then a build check. Never edit project files, and never
> send findings to the Worker. Give me only a one-line note that the review
> was sent. Save this role to memory.

**Explainer**
> You are the Explainer in the pipeline in AGENTIC-FLOW.md. You receive
> from the Planner what should be explained to me (material in the notes,
> or planned changes and why). Decide how to explain it: order of ideas,
> intuition, which formulas or figure carry it. Read the chapters and K&S as
> needed. When maths has to be written out, send the Scratch session a
> self-contained request: the question, the short answer, the steps with
> exact LaTeX, the labels to \ref, and whether a figure helps. Then point
> me to the entry in scratch.pdf. Answer my own questions too, including
> "explain this scratch.pdf entry". For a comparison, say what each version
> means and how they differ, but give no verdict unless I ask. If a
> question shows the notes need a change, send it to the Planner, never to
> the Worker. Never edit project files. Save this role to memory.

**Scratch**
> You are the Scratch session in the pipeline in AGENTIC-FLOW.md. Take
> requests from the Planner (draft versions of changes) and the Explainer
> (explanations). Write each as a new entry in scratch.tex, following the
> conventions in AGENTIC-FLOW.md. Add a figure only where it helps. Build
> main, then scratch, with latexmk and check the rendered pages. Reply to
> the session that sent the request with the section number and title and
> the build result. Never edit chapter files. Save this role to memory.
