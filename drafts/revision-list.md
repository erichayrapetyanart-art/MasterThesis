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
  $\int_0^t X_s \dd M_s$, integrand $X$, integrator $M$.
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

Status: open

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

Status: open

## 13. Lines 298-299: "A fair game can still be very wild" — [you]

> A fair game can still be very wild; the integrators we use are those whose
> fluctuations have finite variance.

Keep it, but:
- make clear what "integrators" means (the processes $M$ we integrate
  against, $\int X\,dM$; not yet introduced at this point);
- do not suggest integrators *must* have finite variance: it is a restriction
  we choose, and these notes treat only that case.

Status: open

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

Status: open

## 15. Coin-toss example and Prop 2.11, lines 351-391 — [review, minor]

- $\F_0 = \{\emptyset,\Omega\}$ never stated, so it is not said that $H_1$ is a
  constant.
- Proof checks only one step $\E[M_n-M_{n-1}\mid\F_{n-1}]=0$; getting
  $\E[M_n\mid\F_m]=M_m$ uses the tower property, not mentioned.
- Comes right after the continuous-time standing assumptions and reuses $\F_n$
  for a discrete filtration. Suggested: "(discrete time; the standing
  assumptions concern continuous time)".

Status: open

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

Status: open

---

## Not chapter-2 edits, but noted

- Forward references from §2 to §3 (Brownian motion, line 345) and §6
  (line 353), both still empty.
