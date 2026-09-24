# The Flashback Theorem

The original Swedish name is **Tibiasatsen**.

The theorem concerns reuse in systems where our own choices can change future availability. The Calendar Collision Theorem reduces time by periodicity. The Railway Theorems reduce simultaneity by coherent residue tuples. The Flashback Theorem reduces **history** by future equivalence.

## Homogeneous reuse

Assume $K$ distinct objects. At each time step exactly $X$ different objects must be selected. Each object may be used at most $R$ times in every $P$-step window.

The effective per-object budget is

$$
R'=\min(R,P).
$$

During $P$ steps the process needs $XP$ uses and the population can provide at most $KR'$, hence

$$
KR'\ge XP
$$

and

$$
K\ge X.
$$

These conditions are also sufficient. Number the objects $0,\ldots,K-1$ and at step $t$ choose

$$
tX,tX+1,\ldots,tX+X-1\pmod K.
$$

Across every $P$ consecutive steps, the $XP$ choices are distributed as evenly as possible modulo $K$. Thus

$$
K_{\min}=\max\{X,\lceil XP/\min(R,P)\rceil\}.
$$

The construction also works for rolling $P$-windows.

## Heterogeneous recurrence times

Let object $j$ require at least $P_j$ steps between uses. Its long-run contribution is at most $1/P_j$ uses per step, so a necessary density condition is

$$
\sum_j\frac1{P_j}\ge X.
$$

At critical density,

$$
\sum_j\frac1{P_j}=X,
$$

there is no long-run slack. After a finite transient, a full-rate loop reduces to an exact $X$-cover of the integers by residue classes.

This special case is closely related to exact covering systems and Pinwheel Covering. <a name="cite-3"></a>[[3]](#ref-3)<a name="cite-4"></a>[[4]](#ref-4)

## Exogenous and endogenous state

**Exogenous state** $q$ is determined by the environment: calendar position, date lockout, or another fixed rule.

**Endogenous state** $z$ is created by previous choices: remaining attempts, cooldowns, depleted resources, or other history that still constrains the future.

The complete future-relevant state is

$$
s=(q,z).
$$

The requirement is that $s$ preserve **all and only information that can still change future validity**.

## The full-rate graph

Fix target rate $X$.

Construct a directed graph whose vertices are future-relevant states and whose edges are valid transitions selecting exactly $X$ objects.

Transitions that require idling are absent.

A system is **self-sustaining at rate $X$** if an infinite run exists from the initial state with exactly $X$ valid choices at every step.

## The Flashback Theorem

If

1. the environment's future-relevant state has a finite representation, and
2. the endogenous future-relevant memory is finite,

then the system is self-sustaining at rate $X$ if and only if the full-rate graph contains a directed cycle reachable from the initial state using only full-rate transitions. <a name="cite-1"></a>[[1]](#ref-1)

![The Flashback Theorem — a reachable full-rate cycle in future-relevant state space](https://raw.githubusercontent.com/GeGGe01/chrono-pi/wiki-canonical/wiki/assets/flashback-cycle.svg)

### Proof

A self-sustaining run gives an infinite path in a finite graph, so some state repeats. The segment between two occurrences contains a reachable directed full-rate cycle.

Conversely, if such a cycle is reachable, follow a full-rate path to the cycle and repeat it forever.

$$
\Box
$$

## Why it is called a flashback

Time does not run backward. The problem returns.

When the entire future-relevant state repeats, the same future problem has returned:

$$
\text{same future-relevant state}
\Rightarrow
\text{same future problem}.
$$

The history leading there may be discarded if it can no longer affect the future.

## A seed is not memory

Historical input is not automatically endogenous state.

A seed chooses a run. Memory changes which later transitions are allowed.

In chrono-pi's Reckoning layer, merge facts act as deterministic parameters for a bounded search window. The same merge description yields the same search, but the result of merge $n$ does not automatically constrain merge $n+1$.

Reckoning is therefore a control case separating parameterization from persistent dynamic memory.

## False flashbacks

If a future-relevant coordinate is omitted, two states may collapse even though their futures differ. This is a **false flashback**.

The opposite error is to preserve irrelevant history forever, making the state space so specific that future-equivalent situations never merge.

> Preserve all and only future-relevant information.

## Same state under the same semantics

Let $\sigma$ denote the rule semantics: calendar definitions, reading rules, versions, and transition rules.

Reuse is really a property of

$$
(s,\sigma).
$$

The same internal state under two different rule versions need not define the same future problem.

Append-only versioning therefore acts as a correctness mechanism: old results retain meaning under their old semantics, while changed rules create a new search space.

## Relation to the Railway Theorems

Let $M$ be peak exogenous lockout.

If $K$ objects exist and exactly $X$ must remain selectable, then

$$
M\le K-X
$$

is a static prefilter.

If it fails, the system is impossible before endogenous memory is considered. If it holds, scheduler choices can still create a future dead end. That is where the Flashback Theorem begins.

## Decidability and state explosion

If the environment has $|Q|$ states and object $j$ has finite internal state space $Z_j$, the direct product may contain up to

$$
|Q|\prod_j|Z_j|
$$

states.

Infinity has disappeared as a logical obstacle, while state explosion remains as an algorithmic one. Once the graph is explicit, cyclic strongly connected components can be found by standard graph algorithms. <a name="cite-2"></a>[[2]](#ref-2)

The hardness did not disappear. It moved.

## Operationalization in chrono-pi

The static CRT core contains a small version of the principle: different search paths that reduce to the same canonical congruence class need not continue as separate futures.

This is not the full dynamic theorem because calendar witnesses are not consumed and the core does not create endogenous memory. That limitation is intentional: the model should identify both where it applies and where it does not.

### Code references

- CRT and deduplication: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/residue/crt.ts
- Reckoning: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/reckon/reckon.ts
- Fortunes: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/reckon/fortunes.ts

## Prior art and references

<a name="ref-1"></a>**[1]** C. Baier & J.-P. Katoen, *Principles of Model Checking*, MIT Press, 2008. Finite-state transition systems, reachability, and liveness. [↩](#cite-1)

<a name="ref-2"></a>**[2]** R. Tarjan, “Depth-First Search and Linear Graph Algorithms”, *SIAM Journal on Computing* 1(2), 1972, 146–160. DOI: 10.1137/0201010. [↩](#cite-2)

<a name="ref-3"></a>**[3]** M. A. Berger, A. Felzenbaum & A. S. Fraenkel, “Lattice parallelotopes and disjoint covering systems”, *Discrete Mathematics* 65(1), 1987, 23–46. [↩](#cite-3)

<a name="ref-4"></a>**[4]** A. Kawamura & Y. Kobayashi, “A Computer-Assisted Proof of the Optimal Density Bound for Pinwheel Covering”, ESA 2026, LIPIcs 388, Article 83. DOI: 10.4230/LIPIcs.ESA.2026.83. [↩](#cite-4)

**[5]** Y. Kobayashi, B. Lin & J. Swernofsky, “Hardness and fixed parameter tractability for pinwheel scheduling problems”, *Theoretical Computer Science* 1077 (2026), 115998.

**[6]** Historical originals: https://www.flashback.org/sp95761587 , https://www.flashback.org/sp95761781 , https://www.flashback.org/sp95794353

### Scope

The abstract finite-state cycle reduction is a standard fact about finite directed graphs and finite-state systems. The contribution claimed here is the modeling layer: connecting periodic search, reuse, future-relevant state, and chrono-pi's implementation.

---

**Previous:** [Railway Theorem III]([en]-Railway-Theorem-III) · **Back:** [[en] Home]([en]-Home)
