# Revision list — Chapter 2 (`chapters/02-processes.tex`)

Passages to rewrite. Ordered by position in the chapter.
Source: **[you]** = flagged by you; **[review]** = from the "Dock mistakes in
main.pdf" session (its importance rating in brackets). Line numbers as of
2026-11-25.

---

## 1. Def 2.1, line 26: $d$ vs. real-valued — [review, medium]

> with values in $(\R^d, \B(\R^d))$

From §2.4 on the text uses $X_t^2$, $(X_v-X_u)(X_t-X_s)$, $\mathcal{M}_2$,
which only make sense for $d=1$; the restriction is never stated.
Suggested: at the start of §2.4 (or the standing assumptions) say "from now on
processes are real-valued ($d=1$)", as K&S do in §1.5.

Resolution (2026-11-25): Def 2.8 defines (sub/super)martingales for
real-valued processes (as K&S 1.3.1). After it: an $\R^d$-valued process is a
martingale if each component is; the rest of §2.4 considers only real-valued
martingales. Def 2.1 keeps $\R^d$.
Background (not in the text): §3 will define $d$-dim. BM; the integral is
built for real-valued processes from §4 on.

Status: done

## 2. Lines 41, 404: integrand letter $F_s$ — [review, medium, notation]

> the integral $\int_0^t F_s \dd W_s$

Italic $F_s$ (integrand) sits next to calligraphic $\F_s$ (filtration). More
widely the integrand is $F$, $X$ or $H$ in different sections, the integrator
$M$, $W$, $X$ or $Y$, and $X$ is also the Langevin solution.
Suggested: one letter for the integrand everywhere (e.g. $H$, as in the
coin-toss example and K&S §3.2). [Correction: K&S §3.2 actually use
$\int X\,dM$, not $H$.]

Resolution (2026-11-25): convention = K&S, integrand $X$, integrator $M$
($W$ for Brownian motion). Line 41 now $\int_0^t X_s \dd M_s$; line 408 now
$\E[(\int_0^t X_s \dd W_s)^2] = \E\int_0^t X_s^2 \dd s$. Coin-toss stake
$H_k$ kept (discrete strategy).

Still to do elsewhere (not chapter 2):
- Ch 1 (motivation) must introduce the notation: say that we want to build
  $\int_0^t X_s \dd M_s$, integrand $X$, integrator $M$. Ch 1 will talk about
  SDEs and integrals, so ch 2 may use the word "integrator" (it does, before
  Prop `prop:mart-props`: "…make square-integrable martingales good
  integrators").
- Ch 6: plan comments and line 80 use $F$ (and $dX$) → $X$, $dM$.
- Ch 4 §good-integrators uses $H\,dY$ → decide ($X\,dY$?).

Status: done (chapter 2)

## 3. Lines 82-84: SDE example for filtrations — [you]

> for an SDE driven by $W$ with a random starting point $X_0$, for instance,
> $\F_t$ contains what is known about both $X_0$ and $W$ up to time $t$.

Problem: reads as if $W$ starts at $X_0$ ($W_0 = X_0$), which makes the
example empty. Resolution (2026-11-25): rewritten — SDE driven by $W$ with
$W_0 = 0$ (e.g. Langevin), solution $X$ starts at random $X_0$ independent of
$W$; $\F_t = \sigma(X_0, W_s; s \le t)$, larger than $W$'s natural filtration.
Note: "independent of $W$" was first dropped from the text, then restored
(2026-11-25, flagged by the review): $W$ is a Brownian motion w.r.t. this
$\{\F_t\}$ only if $X_0$ is independent of $W$, and §4.2, §5.4 rely on it.
Text now: "…to start at a random point $X_0$, chosen independently of $W$."

Status: done

## 4. Lines 94-96: augmentation by null sets — [you]

> This changes no probability of any event; it only allows us to ignore what
> happens on a set of probability zero, without worrying whether that set is
> known at time $t$.

Wanted: a clearer explanation of why augmenting with $\mathcal{N}$ is harmless
and why it matters, e.g. via conditional expectation ($\E[X\mid\F_t]$ is only
defined up to a.s. equality; adding null sets makes every version of it
$\F_t$-measurable).

Resolution (2026-11-25): rewritten — why no probability changes (new events
differ from old ones by null sets), what changes (a.s.-equal random variables
are all measurable), why it matters (conditional expectation unique only a.s.,
integral as $L^2$-limit). The usual-conditions bullet for condition (ii) was
shortened: the repeated "$L^2$-limit" sentence removed, the modification
point kept.

Status: done

## 5. Lines 113-116: right-continuity "has to be assumed" — [review, minor, optional]

> For a continuous process $X$ the natural filtration is automatically
> left-continuous …; it is right-continuity that can fail and has to be assumed.

Correct, but in practice right-continuity is obtained by enlarging the
filtration (augmentation, $\F_{t+}$), not assumed for $\F^X$; for Brownian
motion the augmented natural filtration is right-continuous (K&S Prop 2.7.7).
Suggested: "… and is obtained by enlarging the filtration".

Resolution (2026-11-25): rewritten — can fail even for BM; obtained by
augmentation, K&S Prop 2.7.7 (checked, p. 90: augmented filtration of a
strong Markov process is right-continuous).
Follow-up (2026-11-25, flagged by the review): "and more generally for
strong Markov processes" removed. The term is never defined and needs
stopping times, which the notes avoid. Text now cites K&S 2.7.7 for Brownian
motion only.

Status: done

## 6. Lines 130-133: right-continuity example — [review, minor]

> an event such as "the path exceeds the level $a$ immediately after time $t$"
> belongs to $\F_{t+}$ but possibly not to $\F_t$.

Vague; for a continuous path it is undecidable at time $t$ only when $X_t = a$.
Suggested: write it as $\bigcap_{\varepsilon>0}\{\sup_{t<s<t+\varepsilon} X_s > a\}$
and add "(the interesting case is $X_t = a$)".

Resolution (2026-11-25): only the level-$a$ example, made explicit:
$\bigcap_\varepsilon\{\sup_{t<s<t+\varepsilon} X_s > a\} \in \F_{t+}$; known at
$t$ if $X_t \ne a$, decided only an instant later if $X_t = a$;
right-continuity puts such events in $\F_t$. (Coin-flip example
$X_s = \xi(s-t)^+$ was tried and removed.)

Status: done

## 7. Lines 144-149: motivation for progressive measurability — [review, medium]

> Adaptedness is a condition on each time $t$ separately. … We want such
> quantities to be random variables that are known at time $t$. This needs a
> slightly stronger condition.

Mixes two questions: (a) is $\int_0^t X_s^2\,ds$ a random variable at all (needs
joint measurability); (b) is it $\F_t$-measurable. Under the usual conditions,
adapted + jointly measurable already has a progressive modification (K&S Prop
1.1.12), so "needs" overstates.
Suggested: separate (a) and (b); present progressive measurability as the
clean condition giving both at once.

Resolution (2026-11-25): applied together with item 8 (see there).

Status: done

## 8. Lines 160-163: intuition after Def 2.4 — [review, important]

> Intuitively: the whole path up to time $t$, viewed as a single object, is
> determined by the information at time $t$.

This already holds for every adapted process, so it does not say what
progressive measurability adds (joint measurability in $(s,\omega)$ on
$[0,t]\times\Omega$).
Suggested: present it as "$X$ is one function of $(s,\omega)$ on
$[0,t]\times\Omega$, $\B([0,t])\otimes\F_t$-measurable"; link to §4.4
($L^2([0,t]\times\Omega)$).

Resolution (2026-11-25): applied a revised version building on
`def:measurable`: motivation = measurable gives "random variable", adapted
gives "known at each time", progressive combines them w.r.t. $\F_t$;
intuition = single function of $(s,\omega)$, progressive ⇒ measurable +
adapted, Fubini, K&S 1.1.12 caveat, link to §4.4. Status: done.

Follow-up (2026-11-25, flagged by the review): the motivation said
measurable + adapted does not give $\F_t$-measurability of
$\int_0^t X_s^2\dd s$, while the remark after the definition called the gain
"only technical", which looked like a contradiction. Fixed: the motivation
now says "For a general filtration", and the remark proves that under the
usual conditions measurable + adapted suffices (progressive modification
via K&S 1.1.12, Fubini, null sets in $\F_t$).

Reorder (2026-11-25, user request): §2.2 now runs filtration/adapted/SDE
example → augmentation (second example of a larger filtration, anchor
txt:augmentation, no heading) → progressive measurability (def:prog,
prop:cont-prog) → usual conditions → standing assumptions. The usual
conditions link to the augmentation twice (\hyperref): "the augmented
natural filtration is right-continuous" and in the bullet for (ii).

Progressive vs measurable+adapted (2026-11-25, user request): the paragraph
after the usual conditions keeps the ds-argument (K&S 1.1.12, Fubini, null
sets), then one sentence: progressive measurability is the stronger
condition, needed later, so assumed from now on. (A version explaining the
failure for d<M>_s with <M> not absolutely continuous was tried and removed:
too far ahead for §2.2.) Forward sentence in the progressive paragraph now:
"After the usual conditions are introduced we will compare it with
``measurable and adapted''." The
"measurable + adapted suffices" argument moved to a paragraph after the
usual-conditions bullets; the progressive paragraph ends with "We will see
below that under the usual conditions it is no real restriction."

Note (2026-11-26, Checker review): the two sentences above ("the paragraph
after the usual conditions keeps the ds-argument", "We will see below that
under the usual conditions it is no real restriction") describe text that no
longer exists. The text now has "For a general filtration" at line 150 and
the K&S 1.1.12 paragraph before the usual conditions, with no paragraph after
them. The user chose to leave it like this.

Earlier draft (superseded):

Motivation (replaces lines 144-149):
```latex
Adaptedness is a condition on each time $t$ separately; it says nothing
about $X$ as a function of $s$ and $\omega$ together. The stochastic
integral, however, involves quantities such as $\int_0^t X_s^2 \dd s$,
which use the whole piece of path $\{X_s;\ 0 \le s \le t\}$ at once.
Two questions arise: is such a quantity a random variable at all, and
if so, is it known at time $t$, i.e.\ $\F_t$-measurable? The following
condition answers both at once.
```
Intuition (replaces lines 160-163):
```latex
This adds a third view to the two of Section~\ref{sec:paths}: on
$[0,t] \times \Omega$, $X$ is a single function of the pair
$(s, \omega)$, measurable with respect to time and the information at
time $t$ together. By Fubini's theorem, if $X$ is progressively
measurable and, say, bounded, then $\int_0^t X_s \dd s$ is a random
variable, and an $\F_t$-measurable one. This is the view used in
Section~\ref{sec:ito-choice}, where $X$ is treated as an element of
$L^2([0,t] \times \Omega)$.
```

Status: done

## 9. Lines 183, 200: "Each $X^{(n)}$ is measurable" (proof of Prop 2.5) — [you]

> \emph{Each $X^{(n)}$ is measurable.} … hence itself measurable.

"Measurable" for a process is never defined; only *progressively measurable*
(line 151). K&S's plain "measurable process" (Def 1.1.10) is absent.

Your proposal: write "progressively measurable" here; probably also define
(plain) measurable process.

Update (2026-11-25): "measurable process" is now defined (K&S Def 1.1.6,
`def:measurable`, end of §2.1, with motivation via Fubini). Note: the proof's
"measurable" means $\B([0,t])\otimes\F_t$-measurable on $[0,t]\times\Omega$,
which is *not* the new definition, so the wording here still needs fixing.
Items 7-8 draft may now refer back to `def:measurable` (joint measurability
already introduced; progressive = the version adapted to $\F_t$).

Caveat: $X^{(n)}$ itself is *not* progressively measurable (not even
adapted): $X^{(n)}_s$ uses $X$ at the right endpoint, after $s$. It lives on
$[0,t]$ for one fixed $t$ and is $\B([0,t])\otimes\F_t$-measurable there; only
the limit $X$ is progressively measurable. Possible wording: "Each $X^{(n)}$
is $\B([0,t])\otimes\F_t$-measurable as a map on $[0,t]\times\Omega$."

Resolution (2026-11-25): both places now say
"$\B([0,t])\otimes\F_t$-measurable" (as a map on $[0,t]\times\Omega$);
plain "measurable process" defined separately in §2.1.

Status: done

## 10. Lines 212-217: standing assumptions repeat the probability space — [review, minor, optional]

> From now on we fix a probability space $(\Omega,\F,\Prob)$ …

Already fixed in §2.1 (lines 19-21). Suggested: "We keep the probability space
of §2.1 and fix a filtration …".

Resolution (2026-11-25): §2.1 keeps fixing $(\Omega,\F,\Prob)$ (it is used
before line 279); standing assumptions now fix only the filtration.

Status: done

## 11. Prop 2.7, lines 253-272 (and proof of Prop 2.10, lines 332-339): missing rules — [review, minor]

- Contraction $\E[(\E[Y\mid\mathcal G])^2] \le \E Y^2$ is used in Prop 5.10
  but never stated. Suggested: add as (v).
- Proofs of Prop 2.10 (iii), (iv) take out $X_t-X_s$, $X_s$ without saying why
  the products are integrable (Cauchy–Schwarz); (iii) also uses the tower
  property silently. Suggested: one line "all products are integrable by
  Cauchy–Schwarz".
- Linearity: scalars $a, b \in \R$ not declared.

Resolution (2026-11-25): $a,b\in\R$ declared; (v) contraction in $L^2$ added
(proof: projection does not increase norm); proof of Prop 2.10 now says
products integrable by Cauchy–Schwarz and names the tower property in (iii).

Status: done

## 12. Lines 275-276: verbal reading of the tower property — [you]

> (iii) guessing now what you will guess later, with more information, is the
> same as guessing now;

Wanted: a better interpretation (now "guessing now" on both sides; does not
say what is guessed or why it holds).

Resolution (2026-11-25): rewritten — today/tomorrow reading ($\F_s
\subseteq \F_t$, cannot predict direction of revision), projection picture,
and a reading for new rule (v). Also changed the lead-in sentence before the
proposition ("We introduce the basic properties …").

Status: done

## 13. Lines 298-299: "A fair game can still be very wild" — [you]

> A fair game can still be very wild; the integrators we use are those whose
> fluctuations have finite variance.

Keep it, but:
- make clear what "integrators" means (the processes $M$ we integrate
  against, $\int X\,dM$; not yet introduced at this point);
- do not suggest integrators *must* have finite variance: it is a restriction
  we choose, and these notes treat only that case.

Resolution (2026-11-25): sentence deleted (premature here; the integrator
role of $M$ goes into the ch 1 motivation, see item 2, and ch 4 already
discusses general integrators).

Status: done

## 14. Remark after Prop 2.10, lines 342-346: orthogonality vs. martingale differences — [review, important]

> Property (iii) says increments are uncorrelated … but the stochastic
> integral only uses orthogonality.

Misleading: with random integrands the cross terms vanish because of (ii),
$\E[\Delta X\mid\F]=0$, not mere orthogonality (proof of Prop 2.11, lines
384-389). Uncorrelated but not conditionally centred increments give
$\E[H_j\Delta X_j H_k\Delta X_k]\ne0$ in general. The summary (line 418) has it
right.
Suggested: "… but the stochastic integral uses only (ii), zero conditional
mean given the past, which gives (iii) even after multiplying the increments by
adapted stakes, and not independence."

Resolution (2026-11-25): rewritten as suggested — integral uses (ii); gives
orthogonality even with stakes known at the start of each interval;
orthogonality alone not enough.

Follow-up (2026-11-25, flagged by the review): "any bounded
$\F_s$-measurable $H$" was too weak, since the weight that kills a cross term,
$H_j\Delta X_j H_k$, is not bounded for general square-integrable $X$. Now:
"any $\F_s$-measurable $H$ for which $H(X_t - X_s)$ is integrable, for instance
when $X$ is square-integrable and $\E H^2 < \infty$", with the one-line proof
via taking out what is known (rule (ii), which needs only $ZY$ integrable).
Coin-toss example unaffected ($\xi$ bounded).

Status: done

## 15. Coin-toss example and Prop 2.11, lines 351-391 — [review, minor]

- $\F_0 = \{\emptyset,\Omega\}$ never stated, so it is not said that $H_1$ is a
  constant.
- Proof checks only one step $\E[M_n-M_{n-1}\mid\F_{n-1}]=0$; getting
  $\E[M_n\mid\F_m]=M_m$ uses the tower property, not mentioned.
- Comes right after the continuous-time standing assumptions and reuses $\F_n$
  for a discrete filtration. Suggested: "(discrete time; the standing
  assumptions concern continuous time)".

Resolution (2026-11-25): $\F_0 = \{\emptyset,\Omega\}$ and "(here time is
discrete)" added; proof now states integrability/adaptedness and derives
$\E[M_n - M_m \mid \F_m] = 0$ from the one-step identity via the tower
property.

Re-indexing (2026-11-25, your proposal): stake $H_k$ is now
$\F_k$-measurable and bet on toss $k+1$;
$M_n = \sum_{k=0}^{n-1} H_k (S_{k+1} - S_k)$, $\E M_n^2 = \sum_{k<n} \E H_k^2$.
Matches ch 4's left-endpoint sums $\sum X_{t_i}(W_{t_{i+1}} - W_{t_i})$ and
simple processes ($\xi_n$ is $\F_{t_n}$-measurable). Updated: ch 2 example,
proof, cheating example ($H_k = \xi_{k+1}$); ch 5 lines 194-196; ch 4 line 174.
"Predictable" in the discrete sense is not needed elsewhere (K&S use
progressive measurability).

Status: done

## 16. Lines 395-400: "You cannot beat a fair game" — [you]

> You cannot beat a fair game with a strategy that uses only the past: the
> winnings remain a martingale with mean zero. If the stake were allowed to
> depend on the toss itself, e.g. $H_k = \xi_k$, then $M_n = n$ and we would win
> for sure. This is why integrands must be adapted and evaluated at the left
> endpoint of each interval.

Content correct; needs better formulation. Point to bring out: the stake $H_k$
is fixed before $\xi_k$ is revealed ($H_k$ is $\F_{k-1}$-measurable). For
i.i.d. tosses this makes $H_k$ independent of $\xi_k$; for a general martingale
integrator only $\E[\xi_k\mid\F_{k-1}]=0$ is used (Brownian increments are
independent of the past). In continuous time the analogue is evaluating the
integrand at the left endpoint: it is known before
$W_{t_{k+1}}-W_{t_k}$ happens.

Resolution (2026-11-25): rewritten in the new indexing — stake $H_k$ fixed at
time $k$ before $\xi_{k+1}$ is revealed; cheating example $H_k = \xi_{k+1}$;
stake ↔ integrand at left endpoint $t_k$, known before
$W_{t_{k+1}} - W_{t_k}$. The independence vs. conditional-mean nuance is
covered by the remark after Prop `prop:mart-props` (item 14).

Status: done

---

## Not chapter-2 edits, but noted

- Forward references from §2 to §3 (Brownian motion, line 345) and §6
  (line 353), both still empty.

## Later review points (2026-11-25)

- Measurable processes, line 76: Borel sample paths now justified by
  "sections of a product-measurable function are measurable"; Fubini moved to
  the second claim (exchange of E and the time integral), where it belongs.
  Status: done
- Right-continuity bullet, line 261: "let $X$ be continuous and adapted" now
  comes before the event; added "By continuity the supremum may be taken over
  rational $s$ only, so this event belongs to $\F_{t+}$". Status: done

## Checker review (2026-11-26)

Line numbers as of 2026-11-26, before the edits below.

## 17. Lines 140-145: why augmentation — [review]

> We need this because some processes, the stochastic integral among them
> (Proposition~\ref{prop:m2-complete}), are obtained as almost sure limits of
> adapted processes. … once the null sets are in $\F_t$, the limit is still
> adapted.

Resolution (2026-11-26): rewritten — such processes are first determined only
up to a null set and then replaced by a continuous (or RCLL) modification
(K&S Thm 1.3.13, Prop `prop:m2-complete`); the modification may differ on a
null set not known at time $t$; with all null sets in $\F_t$ it is again
adapted.

Status: done

## 18. Line 150: "For a general filtration" left dangling — [review]

> For a general filtration, however, the two conditions taken separately do
> not guarantee …

The contrast with the usual conditions is no longer made after them (see the
note under item 8).

Resolution (2026-11-26): user decided no change.

Status: closed

## 19. Summary, last bullet (lines 563-566): "orthogonality gives the isometry" — [review]

> left endpoints keep the mean zero, and orthogonality gives the isometry.

Same issue as item 14: the isometry uses zero conditional mean, not bare
orthogonality.

Resolution (2026-11-26, revised in round 2, see item 25): now "… left
endpoints keep the mean zero, and since each increment has zero conditional
mean given the past, it stays mean-zero when multiplied by anything known at
the start of its interval; so the stake-weighted increments are orthogonal,
which gives the isometry."

Status: done

## 20. Lines 374-375: reading of rule (v) — [review]

> (v) Averaging does not increase the size of a random variable.

Resolution (2026-11-26): "size" → "norm", matching "a projection does not
increase the norm" (line 362).

Status: done

## 21. Condition (ii) bullet (lines 283-290): "In particular" — [review]

Resolution (2026-11-26): user keeps the current text ($\mathcal{N} \subseteq
\F_0$ is the reason for the augmentation).

Status: closed

## 22. Lines 402-404: RCLL convention — [review]

> so this version is essentially unique, and from now on we always consider it.

Resolution (2026-11-26): now "so this version is essentially unique. From now
on every martingale is taken in this version; this completes our standing
assumptions."

Status: done

## 23. Coin-toss setup (lines 476-483): repetition — [review]

> The stake must be chosen \emph{before} the toss, using only what is known at
> time $k$, … Here $\F_k$ is what we know at time $k$ … becomes known only at
> time $k+1$.

Resolution (2026-11-26): condensed to "The stake is chosen before the toss,
from the outcomes of the first $k$ tosses, so $H_k$ is $\F_k$-measurable;
assume also that it is bounded. The next toss $\xi_{k+1}$ is independent of
$\F_k$, and the result of the bet, $H_k\,\xi_{k+1}$, becomes known only at
time $k+1$."

Status: done

## 24. Line 122: right-continuity of $\sigma(X_0, W_s;\ s \le t)$ — [review]

> \F_t = \sigma(X_0,\ W_s;\ 0 \le s \le t).

This filtration need not satisfy the usual conditions; its augmentation is
right-continuous (cf. K&S §5.2).

Resolution: open. Check the K&S §5.2 reference before citing.

Status: open

## 25. Summary, last bullet (lines 567-573): logic of the round-1 wording — [review]

> left endpoints keep the mean zero, and because the increments have zero
> conditional mean they are conditionally uncorrelated given the past, so the
> stake-weighted increments are orthogonal, which gives the isometry.

"Conditionally uncorrelated" is not the step that is used; what matters is
that zero conditional mean survives multiplication by a stake known at the
start of the interval.

Resolution (2026-11-26): now "… left endpoints keep the mean zero, and since
each increment has zero conditional mean given the past, it stays mean-zero
when multiplied by anything known at the start of its interval; so the
stake-weighted increments are orthogonal, which gives the isometry."

Status: done

## 26. Line 376: rule (v) "norm" — [review]

> (v) Averaging does not increase the norm of a random variable.

Resolution (2026-11-26): "norm" → "$L^2$ norm".

Status: done

## 27. Lines 406-408: link to the standing assumptions — [review]

> … this completes our standing assumptions.

Resolution (2026-11-26): anchor `txt:standing` (\phantomsection) before
\paragraph{Standing assumptions.} (line 294); text now "this completes the
\hyperref[txt:standing]{standing assumptions} of
Section~\ref{sec:filtrations}."

Status: done

## 28. Proof of `prop:mart-transform` (lines 515-520): overfull hbox — [review]

> expand $M_n^2 = \sum_k H_k^2\xi_{k+1}^2 + 2\sum_{j<k} H_j\xi_{j+1}
> H_k\xi_{k+1}$.

Resolution (2026-11-26): the expansion is now a display with explicit ranges
$\sum_{k=0}^{n-1}$ and $\sum_{0 \le j < k \le n-1}$.

Status: done

## 29. Section titles with math: hyperref "Token not allowed in a PDF string" — [review, technical]

Resolution (2026-11-26): math in six subsection titles wrapped in
\texorpdfstring{$…$}{plain text} (04 §4.4, 05 §5.4 and §5.6, 06 §6.4, 07 §7.1,
A §A.1); `_`/`^` in bookmark text written as \textunderscore /
\textasciicircum. Printed titles unchanged; no such warnings left in main.log.

Status: done

## 30. Condition (i) bullet: mention Thm 1.3.13 as the main use of right-continuity — [review]

Resolution (2026-11-26): user chose no change.

Status: closed

---

## Section 3 (2026-11-26)

## 31. Plan for Section 3 revised — [you]

Resolution (2026-11-26): PLAN comments in `chapters/03-brownian-motion.tex`
replaced by the approved versions:
- D1 (version A): §3.3 shows $W_t^2 - t$ is a martingale, names it
  $\qv{W}_t = t$ and refers to §5.4 (`sec:qv-bm`) for the name and the proof.
- D2 (version B): `prop:bm-qv` and `cor:bm-inf-var` (with proofs and the
  scaling intuition) to be moved from §4.2 (`sec:bm-variation`) to §3.4;
  §4.2 will then only cite them; labels kept.
- D3 (version A): figure for §3.1.

Status: done

## 32. §3.1 "From a random walk to Brownian motion" written — [you]

Resolution (2026-11-26): written (version A, coin-toss opening): scaled walk
$S^h_t = \sqrt{h}\,S_{\lfloor t/h\rfloor}$, why $\sqrt{h}$, CLT and Donsker
(K&S Thm 2.4.20), remark on Gaussian steps / Euler--Maruyama; label
`sec:rw-to-bm`. Figure `fig:rw-to-bm` = `figures/rw-to-bm.pdf`, produced by
`figures/make-rw-to-bm.py` (seed 3, one path at $h = 1/10, 1/100, 1/1000$).
`\usepackage{graphicx}` added to `preamble.tex`.

Status: superseded by 33

## 33. §3 opening and §3.1 rewritten as Version C — [you]

Resolution (2026-11-26): 3.1 rewritten as Version C (physical intro with
features (a)-(c); coin-toss discretization; jump size from (c) with scale
$c$, then $c = 1$; CLT; no Donsker, no Langevin link; no figure;
`figures/` and graphicx removed (scratch.tex updated by Scratch first)).
Checker's round-2 points: 1 (figure) moot, 2 shortened to "the two
versions agree at the grid times", 3/5/6 moot (sentences gone), 4 moot
(remark gone), 7 applied in the 3.2 plan.

Status: done

## 34. Checker review of Version C (2026-11-27) — [review]

Resolution (2026-11-27): (a) rewritten to separate the Markov property from
the independence of the move (user wording); grid device kept with a
one-sentence remark on other $s$, $t$, $h$; Brown's particles (released from
pollen grains); (c) says variance; "(for the step path)" and "together with
continuous paths (a particle does not jump)"; link to Section 2.4 for the
coin tosses: user decision, no link.

Status: done

## 35. Round 4 (2026-11-27) — [review]

Resolution (2026-11-27): five wording fixes after the Checker's round-3
review (particle vs grain, size → variance, off-grid jump count
$\lfloor t/h\rfloor - \lfloor s/h\rfloor$, "real particle", independent
increments imply Markov).

Status: done

## 36. §3.2 "Definition and elementary properties" written — [you]

Resolution (2026-11-28): written (Version D from scratch `wb:draft-ch3-2`):
lead-in, K&S Def 2.1.1 (`def:bm`), filtration paragraph, Prop
`prop:bm-elementary` (moments, stationary independent increments,
martingale, with proofs), $d$-dim. Def `def:bm-d`, Gauss kernel
$p(y \mid x, \Delta t)$ (`eq:gauss-kernel`) and finite-dimensional
distributions (`eq:bm-fdd`), heat-equation remark. Decisions: the martingale
property stays in 3.2 (no separate subsection); $d$-dim. in 3.2; proofs kept;
lead-in A. Note: the heat-equation remark is provisional, to be reviewed when
Section 8 is written.

Status: done

## 37. Appendix A.2 "Proofs for Section 3" added — [you]

Resolution (2026-11-28): Dynkin's theorem (`thm:dynkin`, cited) and Lemma
`lem:indep-incr` (proof of K&S Problem 2.1.4); §3.2 cites the lemma instead
of the problem. The old A.2 "Proofs for Section 5" is now A.3.

Status: done

## 38. Section 3 plan (2026-11-28) — [you]

Resolution (2026-11-28): PLAN stubs in place — 3.3 two constructions
(`sec:bm-construction`; the Wiener 1923 remark moves there), 3.4 path
properties (`sec:bm-rough`; move `prop:bm-qv`, `cor:bm-inf-var` from 4.2),
3.5 weak convergence / Wiener measure (`sec:wiener-measure`), 3.6 Markov
property and Brownian family, BM from $x$ as $x + W$ (`sec:bm-markov`), 3.7
Brownian filtration, right-continuity proof with the notes' null sets of
$\F$ (`sec:bm-filtration`); 3.5–3.7 optional. Also open: when 3.4 exists,
§5.4 (`sec:qv-bm`) should cite `prop:bm-elementary`(iii) and 3.4 instead of
"properties recalled in Section 4.2".

Status: open

## 39. Section 3.2, Checker round 1 — [review, minor]

Six fixes: (1) lead-in continuity: the limit gives the increment law, and
continuous paths are added in the definition; (2) filtration paragraph: the
hypothesis is independence of the increments over every partition
$0 = t_0 < \dots < t_n$; (3) the remark after `prop:bm-elementary` reads
"features (a) and (c) together"; (4) the $d$-dim. converse cites
`lem:indep-incr`, and the lemma is stated and proved for $\R^d$-valued
processes; (5) appendix numbering via `\counterwithin{definition}{subsection}`
after `\appendix` (results now A.2.1, A.2.2, ...); (6) the `eq:bm-fdd` proof
names $Y_j$, $y_j$ and uses $p(x_j - x_{j-1} \mid 0, \Delta t) =
p(x_j \mid x_{j-1}, \Delta t)$.

Resolution (2026-11-28): applied.

Status: done

## 40. Section 3.2, Checker round 2 — [review, minor]

Four fixes: the lead-in is shortened to a pointer, since 3.1 already states
the properties; (ii) of `prop:bm-elementary` is extended to the
$\R^d$-valued increments in the $d$-dim. paragraph; the closing sentence of
Appendix A.2 adds continuity; the quantifier "for all $0 \le s < t$" is made
explicit in the filtration paragraph.

Resolution (2026-11-28): applied.

Status: done

## 41. Appendix A.2 "Proofs for Section 2" — [you]

Resolution (2026-11-28): new subsection `app:proofs-sec2` before the
Section 3 proofs (which become A.3; Section 5 proofs become A.4). Contents:
`lem:ce-basic` (uniqueness, positivity); proof of `prop:cond-exp` (i)–(v),
including the projection description; `lem:mod-indist` (K&S Pb 1.1.5);
`lem:augmentation` (K&S Pb 2.7.3; this resolves where the "Step 0" for
Section 3.7 goes). Section 2 now points to the appendix in four places.
Existence of conditional expectation (Radon–Nikodým) stays cited, and so do
K&S 1.1.12 and 1.3.13.

Status: done

## 42. Appendix "Proofs for Section 3": Dynkin with π/λ-systems — [you]

Resolution (2026-11-28): `def:pi-lambda` added with a short motivation,
`thm:dynkin` restated as the π–λ theorem, and the proof of `lem:indep-incr`
now uses the new wording.

Status: done

## 43. Appendix A.2/A.3, Checker round 1 — [review, minor]

Six fixes: in (iii) the special case $\E[\E[Y \mid \mathcal{G}]] = \E Y$
now comes from $A = \Omega$ in `eq:ce-def`; in (iv) the product formula is
proved for a separate $\sigma(Y)$-measurable variable $U$; `lem:augmentation`
is cited as "cf." K&S Pb 2.7.3, with a remark on the completion; the
measurability consequence is closed via some $B \in \mathcal{H}$; the
motivation says "probability measures"; and a remark gives Billingsley's
definition of a λ-system. Follow-up (Planner): the completion remark now
says that K&S work with sub-σ-fields of $\F^X_\infty$ and the null sets of
the completion of $(\Omega, \F^X_\infty, \Prob)$.

Resolution (2026-11-28): applied.

Status: done

## 44. Section 3.2: remark after prop:bm-elementary removed — [you]

Resolution (2026-12-01): the remark after `prop:bm-elementary` was deleted
at the user's request. It linked (iii) to features (a)/(c), $\qv{W}_t = t$
(K&S p. 48) and the Itô isometry.

Status: done

## 45. Section 3.3 Existence written — [you]

Resolution (2026-12-02): written from scratch `wb:draft-ch3-3` (as edited
by Scratch). Contents:
- cylinder sets $C^A_{\mathbf{t}}$ (`eq:cylinder`) and the law $\Prob^X$ of
  a process (`eq:path-law`, `eq:fdd-from-P`);
- consistent families (`def:consistent`) and Daniell–Kolmogorov
  (`thm:daniell-kolmogorov`, stated);
- $Q_{\mathbf{t}}$ by the Gauss-kernel integral (`eq:bm-fdd-family`), with a
  consistency proof (`lem:bm-consistent`; (b) by integrating out);
- Corollary `cor:bm-canonical` (the canonical process) and the
  non-measurability of $C[0,\infty)$ (K&S Ex. 2.2.7);
- the Hölder definition (`def:holder`) and Kolmogorov–Čentsov
  (`thm:kolmogorov-centsov`, stated, pathwise form `eq:kc-holder`);
- the existence theorem `thm:bm-exists`, with a gluing proof via
  `eq:bm-moments`;
- the Hölder remark (exponents below 1/2 yes, above 1/2 no, Evans §3.4 / K&S Ex. 2.9.21).

Appendix A.3 gains `lem:gauss-facts` (kernel form of (a), moments in (b)).
Open: where the Lévy–Ciesielski construction goes (a PLAN comment sits at
the end of 3.3).

Status: done

## 46. Section 3.3, Checker round 1 — [review]

Resolution (2026-12-02): accepted
- 1: the sharpness statement now cites Evans §3.4 and K&S Ex. 2.9.21 and
  spells out the pointwise meaning (at no $t$ is
  $|W_{t+h} - W_t| \le K h^\gamma$ for all small $h$);
- 2: $W$ inherits the Hölder property from the Kolmogorov–Čentsov
  modification $\tilde W^T$ via `lem:mod-indist`;
- 4: the Hölder constant is $K$ (was $\delta$) in `def:holder`, the
  paragraph after it and `thm:kolmogorov-centsov`;
- 6: "by (a)" dropped in the proof of `lem:bm-consistent`(b);
- O3: "for each such $\gamma$" added to `thm:kolmogorov-centsov`;
- O5: the lead-in to `cor:bm-canonical` shortened;
- O4: `lem:gauss-facts`(a) says "for $d = 1$".

Dropped: 3, 5, O1, O2 (user: obvious / not needed).
Open: O6 (plural "constructions" in 3.2) until the Lévy–Ciesielski
placement is decided.

Round 2 (Checker): M1 quantifier on K, M2 index n,T and 'almost all
paths' — applied 2026-12-02.

Status: done

## 47. Section 3.4 A second construction written — [you]

Resolution (2026-12-05): Section 3.4 A second construction written
(Lévy's interpolation, K&S §2.3 with the proof of Exercise 2.3.3; Haar
basis as another view; threshold $2\sqrt{n}$ in the convergence lemma);
Appendix A.3.4 revised (a), new (c), (d); 3.2 "constructions" now cites
3.3 and 3.4 (O6 closed) — applied 2026-12-05, from scratch
`wb:ch3-4-draft`.

Status: done

## 48. Section 3.4, Checker round 1 — [review]

Resolution (2026-12-05): applied
- M1/M2: the Haar series as an informal derivative, no $L^2$ convergence;
- M3: Fatou for events, Billingsley 4.1;
- O1: no $+\varepsilon$ on the limsup side;
- O2: the figure comments;
- O3: the orthonormality parenthesis, with K&S cited for completeness;
- O6: "displacements";
- O8: parentheses;
- O10: A.3.4(d) letters $U$, $V$, $\sigma^2$;
- O9: history (K&S Ch. 2 intro).

Declined: O4, O5, O7.

Round 2 (Checker): O-a lead-in sentence order, O-b 'almost surely
uniformly' — applied 2026-12-05. Section 3.4 closed.

Status: done

## 49. In-text K&S Problem pointers removed — [you]

Resolution (2026-12-09): In-text K&S Problem pointers removed where an
appendix lemma proves the fact (02:51, 03:553) — applied 2026-12-09.

Status: done

## 50. Section 3.5 written — [you]

Resolution (2026-12-09): Section 3.5 written: scaling heuristic
(`eq:scaling`), `prop:bm-qv` and `cor:bm-inf-var` moved from 4.2 with
proofs, $(\dd W)^2 = \dd t$ (`eq:dw2-dt`), `thm:bm-nowhere-diff` stated
with proof pointer to Evans 3.4.2 / K&S 2.9.18, meaning remark; 4.2
reduced to a recap; 5:340 now cites `sec:bm-def`. Applied 2026-12-09.

Round 1 (Checker): M1–M4, O1–O8 applied 2026-12-09; M5 dropped, the
Langevin equation is not mentioned in 3.5 (user: that idea belongs to
Section 1).

Round 2 (Checker): closed; O-a–O-e applied 2026-12-09.

Lévy's modulus of continuity added as `thm:levy-modulus` at the end of
3.5 (user request), 2026-12-09; Checker rounds 1–6 closed, 2026-12-09.

Round 3 (Checker): closed; O-1, O-3, O-4, O-5 (variant), O-7 applied,
O-2 moot, O-6 left; closing remark rewritten without the Lévy sentence
(user), one-sided-form sentence after the proof of `thm:bm-nowhere-diff`
removed (user), 2026-12-09.

Round 4 (Checker): M1 scaling clause and O1 applied, O2 left, 2026-12-09.

Round 5 (Checker): closed, 2026-12-09.

Round 6: modulus constant reworded as (1 ± ε) g to free the letter c for
the scaling clause (clause later removed), 2026-12-09.

User revision 2026-12-09 (evening): scaling/shift sentence removed from
the end of 3.5 and ', on any interval,' dropped from the final sentence;
the every-interval extension moves to a planned optional section on
Lévy's modulus (item 51).

User revision 2, 2026-12-09: Lemma lem:bm-scaling (Brownian scaling, K&S
Lemma 2.9.4) with proof and the magnifying-glass paragraph added before
the pointwise Hölder definition in 3.5 (scratch wb:ch3-6-levy block A;
the fixed-time argument was dropped at the user's request). Theorem
numbers in 3.5 shift by one.

Round 7 (Checker, scaling lemma): m1 usual-conditions clause in the
proof, O1 magnifying-glass sentence made accurate, O2 header cites
Lemma 2.9.4(i); O3 (every-[0,c] clause after Thm 3.19) not applied,
reserved for item 51; 2026-12-09; O1 (proof split into two sentences)
applied afterwards.

Status: done (pending commit)

## 51. Optional Section 3.6: Lévy's modulus of continuity (dropped)

Status: dropped by the user 2026-12-09 ('what we have in 3.5 is fine');
the draft (uniform-bound reading, lower-half proof, every-interval
extension, LIL remark) is archived in
drafts/scratch-dropped-entries-2026-12-09.tex by Scratch. The
every-interval extension of Thm 3.19 is therefore not in the notes; 3.5
states it on [0,1] only.

Content: new optional subsection `sec:levy-modulus` between 3.5 and the
planned Wiener-measure section; Theorem 3.19 read as a uniform bound
(1 ± ε) g; proof of the lower half (Borel–Cantelli on a geometric grid,
needs a lower Gaussian tail bound as Lemma A.3.4(e)); extension to every
interval via `lem:bm-scaling` (Lemma 3.17, in 3.5 since item 50) and a
shift, √c g(δ/c) ~ g(δ), countably many rational intervals; optional
remark on the law of the iterated logarithm. (Scaling lemma and
magnifying-glass picture moved into 3.5 under item 50; fixed-time
argument dropped by the user.) PLAN comments 3.6–3.8 would become
3.7–3.9.

## 53. Section 4 finished (edits E1–E11)

Status: closed 2026-12-10 (Checker round 2 m1 applied)

Content: E1 4.1 links to `eq:total-variation` (new label in 3.5),
continuity of the integrator, partition notation kept; E2 class of X at
the start of 4.4; E3 grid-martingale illustration in item 2; E4
'adapted' in `lem:step-approx`; E5 Riesz–Fischer cite (Billingsley §19),
interlacing, 'for each t separately', continuous martingale pointer; E6
localization citation narrowed; E7 the clock ⟨M⟩ paragraph with
⟨W⟩_t = t and the advice to read Section 6 with M = W; E8 'main line'
clause; E9 why the Stieltjes integral fails (measure mass, bound
C Σ|ΔW_i|); E10 X^Π constant on the intervals; E11 proof of
`lem:step-approx` restructured with displays and the hypothesis named.
User decision 2026-12-09: Sections 4 and 5 keep their content, Section 6
to be written for M ∈ M_2^c with Brownian examples (item 54, to be
planned).

Round 1 (Checker): M1 completeness clause, m1–m4, O1, O3, O5 applied,
2026-12-10; O2, O4 left.

Round 2 (Checker): m1, the closing sentence of 4.5 reworded to 'skip
Section 5 except for 5.6', 2026-12-10.

## 55. Section 5 adjustments (optional section)

Status: closed 2026-12-11 (superseded by item 56; the 5.6 reminder is
extended there as S0)

Content: 5.6 opens with a reminder of M_2 and M_2^c for readers who skip
Section 5; further changes to follow (Checker report on Section 5).

## 56. Section 5 made optional: S0–S10 (S9 by option (a), S10(b) deferred to the reading-guide page)

Status: applied 2026-12-11; Checker: closed 2026-12-12 (rounds 1–10: S0–S10, F1–F7, G1–G6, H1–H3, J1, K1–K4, L1–L2, M1–M4, N1–N2); committed e0b4d44 2026-12-13.
G1–G6: 'clock' replaced by 'growth part of M²' throughout (user decision 2026-12-12).
J1: 4.5 first paragraph shortened to the idea of ⟨M⟩ (user, 2026-12-12) (J1 supersedes H2–H3 in 4.5; H1 in Section 5 stands).
K1, K2, K4 applied (round 5).
L1: conditional-variance formula inline in 4.5.
L2: conditional-variance formula braced so it breaks only after "=", with "for 0 ≤ s ≤ t" (Checker round 7).
M1: Poisson example removed from 5.5. M2: K&S Theorem 1.5.13 cited for the non-square-integrable case. M3: duplicate citation removed (Checker round 9). M4: "the proof in Karatzas and Shreve" wording.
N1: 5.6 opening reduced, the reminder S0 is now redundant with the introduction (user, 2026-12-12). N2: 5.6(a) cites the introduction and eq:qv-cond-var (Checker round 10).

Content: S1 new opening of Section 5 with `thm:qv-summary` (Theorem 5.1,
quadratic variation in four parts) and a reading guide (main line needs
only the introduction and 5.6); S2 Doob–Meyer citations split (Problem
1.4.9; Theorem 1.4.14 and Problem 1.4.13 for continuity); S3 'small in
probability, uniformly over partitions of small mesh'; S4 cross-variation
proposition cites Problem 1.5.7 and p. 31; S5 symmetry and triangle
inequality in 5.6(c); S6 Section 5.4 shortened, W ∈ M_2^c taken from
`prop:bm-elementary`(iii); S7 closing of 5.6 speaks of ∫X dM; S8(i)
pointer in Section 2 marks Section 5 optional, S8(ii) Problem 1.5.11
cited for the p-th variations; S9(a) end of 5.3 says the rule is proved
in Section 7 for X = W (Lemma `lem:weighted-qv` to be cited when Section
7 exists); S10(a) 4.5 'except for its introduction and Section 5.6';
S0 5.6 opens with M_2, M_2^c and the submartingale property. Theorem
numbers in Section 5 after 5.1 shift by one; main.pdf now 45 pages.

## 57. Proposition 5.11 (prop:m2-complete): full proof

Status: applied 2026-12-12; Checker: closed 2026-12-12; committed edf810b 2026-12-13.

Content: Proposition 5.11 (prop:m2-complete): full proof in place of the idea of proof; vector-space clause in the 5.6 opening (user, 2026-12-12).
