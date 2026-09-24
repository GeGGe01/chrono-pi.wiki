# The Flashback Theorem I — from reuse to state

The original Swedish name is **Tibiasatsen**.

The starting problem is simple: a finite population of objects must be reused at a fixed rate, while each use may make an object temporarily unavailable.

The key question is therefore not merely how many objects exist, but **what makes a used object available again**.

## R uses in P steps

Assume $K$ distinct objects.

At each time step, exactly $X$ different objects must be selected.

Each object may be used at most $R$ times in every $P$-step window.

Since the same object can be selected at most once in a single step, its effective budget is

$$
R'=\min(R,P).
$$

During $P$ steps the process must perform

$$
XP
$$

uses, while the population can provide at most

$$
KR'
$$

uses.

Hence

$$
KR'\ge XP
$$

and also

$$
K\ge X.
$$

## Exact bound

These conditions are also sufficient.

Number the objects

$$
0,1,\ldots,K-1.
$$

At step $t$, choose

$$
tX,tX+1,\ldots,tX+X-1
\pmod K.
$$

Across any $P$ consecutive steps, the schedule contains exactly $XP$ consecutive integers modulo $K$.

Each object is therefore selected either

$$
\left\lfloor \frac{XP}{K}\right\rfloor
$$

or

$$
\left\lceil \frac{XP}{K}\right\rceil
$$

times.

Since

$$
KR'\ge XP,
$$

we have

$$
\left\lceil \frac{XP}{K}\right\rceil\le R'.
$$

Thus the exact minimum population is

$$
K_{\min}
=
\max\left(
X,
\left\lceil
\frac{XP}{\min(R,P)}
\right\rceil
\right).
$$

The same construction also satisfies the stronger rolling-window interpretation.

## Individual clocks

Now let object $j$ require at least $P_j$ steps between uses.

Its long-run contribution is at most

$$
\frac1{P_j}
$$

uses per step, so sustaining total rate $X$ requires

$$
\sum_j\frac1{P_j}\ge X.
$$

This condition is necessary but not sufficient.

Average capacity does not determine whether the capacity can actually be placed in time.

## Critical density

The rigid case is

$$
\sum_j\frac1{P_j}=X.
$$

There is no long-run slack.

In a self-sustaining full-rate run, only finitely many gaps can exceed their minimum separations, and no object can disappear permanently without dropping total capacity below $X$.

After a finite transient, every object must therefore recur exactly periodically:

$$
t\equiv r_j\pmod{P_j}.
$$

Critical full rate becomes an exact covering problem:

> A critical self-sustaining loop exists if and only if the periods can be assigned residue classes forming an exact $X$-cover of the integers.

## Density can say yes while geometry says no

For

$$
X=1,\qquad P=\{2,3,6\},
$$

the density is exactly one:

$$
\frac12+\frac13+\frac16=1.
$$

Yet no complete loop exists.

The residue geometry does not admit the required exact cover.

This connects the problem to established work on **Pinwheel Covering** and **exact covering systems**.

## Exogenous lockouts

The reuse rule above is endogenous: the lockout is created by the scheduler's own choices.

A different layer consists of exogenous periodic lockouts.

Let object $i$ be blocked on

$$
B_i\subseteq\mathbb Z/P_i,
$$

with

$$
d_i=|B_i|.
$$

Define

$$
O(t)=\sum_i\chi_i(t)
$$

and

$$
M=\max_t O(t).
$$

If $K$ objects exist and exactly $X$ must remain selectable, then

$$
M\le K-X.
$$

Railway Theorem I therefore becomes a static prefilter before the dynamic reuse problem is considered.

## Why this leads to the Flashback Theorem

With identical objects, capacity has a closed form.

With heterogeneous clocks, exogenous lockouts, and history-dependent reuse, a single total no longer captures the future.

The future-relevant state itself must be modeled.

That is the transition to The Flashback Theorem II.
