# Chrono-pi — the mathematics

This is the canonical, revised exposition of the mathematics behind chrono-pi.

The Flashback posts are historical originals. They establish provenance and show how the ideas developed, including earlier formulations and corrections. The wiki is the **Source of Truth** for the current mathematical model. Corrected results are stated directly, established prior art is identified explicitly, and implementation is used as evidence of operationalization.

## Introduction — perfect π-days

**Perfect π-days** defines the base problem: an absolute day is read through a specified calendar and a specified date-reading rule. A hit occurs when the resulting digit sequence matches the chosen prefix of π.

JDN is the common object. Calendar dates are different readings of the same absolute day.

## Theorem 1 — the Calendar Collision Theorem

The **Calendar Collision Theorem** characterizes when two or more periodic calendar readings can hit simultaneously.

Its core objects are periods, active residue sets, gcd compatibility, Bézout's identity, the generalized Chinese Remainder Theorem, and witness classes modulo the supercycle.

Multiple calendars belong on the same page. They are the same theorem in higher dimension, not separate theorems.

## Theorems 2–4 — Railway Theorems I–III

The Railway material genuinely consists of three different theorems.

1. **Railway Theorem I — capacity and peak lockout**
2. **Railway Theorem II — simultaneity**
3. **Railway Theorem III — the witness space**

## Theorem 5 — The Flashback Theorem

The original Swedish name is **Tibiasatsen**.

The theorem addresses what the static calendar core does not: endogenous memory.

If all information that can still affect the future has a finite state representation, the existence of an infinite full-rate run reduces to the existence of a reachable full-rate cycle in a finite directed graph.

The canonical page therefore combines reuse budgets, exogenous and endogenous state, the full-rate graph, the finiteness reduction, future equivalence, false flashbacks, semantic versioning, and operationalization in chrono-pi.

## Reading order

1. [Perfect π-days]([en]-Perfect-π-days)
2. [Calendar Collision Theorem]([en]-Calendar-Collision-Theorem)
3. [Railway Theorem I]([en]-Railway-Theorem-I)
4. [Railway Theorem II]([en]-Railway-Theorem-II)
5. [Railway Theorem III]([en]-Railway-Theorem-III)
6. [The Flashback Theorem]([en]-The-Flashback-Theorem)

## Editorial principles

- The wiki is SoT; Flashback is historical provenance.
- Corrected results are stated directly.
- Self-corrections are not retained as narrative structure.
- Each theorem distinguishes its own definitions/results from established prior art.
- Calendar conventions and model choices are explicit.
- Examples may remain lively, but the canonical text should be citable outside the forum context.
- Source-code references are evidence of operationalization, not substitutes for mathematics.
- A new rule version means new semantics; old results are not automatically reusable.

## References and provenance

- N. Dershowitz & E. M. Reingold, *Calendrical Calculations*, Cambridge University Press.
- C. Baier & J.-P. Katoen, *Principles of Model Checking*, MIT Press, 2008.
- R. Tarjan, “Depth-First Search and Linear Graph Algorithms”, *SIAM Journal on Computing* 1(2), 1972, 146–160.
- Historical Flashback posts are linked from the corresponding theorem pages.
- Implementation: https://github.com/GeGGe01/chrono-pi
