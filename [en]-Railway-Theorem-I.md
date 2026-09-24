# Railway Theorem I — capacity and peak lockout

Railway Theorem I addresses the simplest question in a periodic resource system:

**How large can simultaneous load become, and how much capacity is required to keep enough resources free at every instant?**

This is a static capacity problem. The exact structure of simultaneity is developed in Railway Theorems II and III.

## Periodic active sets

Let system (i) have period (P_i).

During some residues modulo (P_i), the system is active or blocking. Let

[
B_i \subseteq \mathbb Z/P_i
]

be that set and define

[
d_i=|B_i|.
]

Let

[
\chi_i(t)=
\begin{cases}
1, & t \bmod P_i \in B_i,\\
0, & \text{otherwise.}
\end{cases}
]

The simultaneous load is

[
O(t)=\sum_i \chi_i(t).
]

The whole system repeats after the supercycle

[
L=\mathrm{lcm}(P_1,\ldots,P_n).
]

One (L)-window therefore contains the entire periodic future.

## Peak lockout

Define

[
M=\max_t O(t).
]

(M) is the maximum simultaneous load, or under the lockout interpretation, the maximum number of blocked objects at once.

If there are (K) objects in total and at least (X) must remain free at every time, then

[
K-O(t)\ge X
]

for every (t). Equivalently,

[
M\le K-X,
]

or

[
K\ge X+M.
]

This is the exact static capacity condition once (M) is known.

## The density lower bound

System (i) is active for the fraction

[
\frac{d_i}{P_i}
]

of time. Hence the mean simultaneous load is

[
\rho=\sum_i \frac{d_i}{P_i}.
]

Since (M) is an integer and cannot lie below the mean,

[
M\ge\lceil\rho\rceil.
]

Therefore the cheap necessary capacity condition is

[
K\ge X+\lceil\rho\rceil.
]

This is a lower bound, not a complete solution. Density measures total activity but does not describe how periodic structures can lock together.

## Phases as decisions

If the systems have free phases (
arphi), define

[
M^*=\min_{\varphi}\max_t O_{\varphi}(t).
]

A capacity (K-X) is sufficient exactly when

[
M^*\le K-X.
]

This separates a fixed schedule from an optimization problem. In the first case, the peak is measured. In the second, phases are chosen to minimize it.

## Flexible capacity and fixed resources are different problems

If each arrival may use any currently free resource, the relevant quantity is simply

[
M=\max_t O(t).
]

If each periodic system must instead return to the same fixed resource on every recurrence, the problem becomes graph coloring.

Construct the conflict graph (G):

- one vertex per periodic system,
- an edge between two systems if they can ever be active simultaneously.

The minimum number of fixed resources is then

[
\chi(G),
]

the chromatic number of the graph.

These two quantities need not coincide.

## A small counterexample

Consider three systems of period (6):

[
A=\{0,1,2,3\},
]

[
B=\{2,3,4,5\},
]

[
C=\{4,5,0,1\}.
]

Every pair overlaps, so the conflict graph is a triangle and requires three colors:

[
\chi(G)=3.
]

Yet exactly two systems are active at every residue modulo (6). Hence

[
M=2.
]

Therefore

[
M=2
\qquad\text{while}\qquad
\chi(G)=3.
]

This is why the phrase "how many resources are needed?" must be specified carefully. Flexible capacity and fixed reuse constraints are different problems.

## Why density is not enough

Density can be a useful lower bound, but it does not see residue geometry.

Two instances can have the same (
ho) and very different peak lockout because their periods and active residues interact differently.

This is where gcd and CRT structure become necessary.

Railway Theorem I relates peak lockout to capacity.

Railway Theorem II characterizes exactly when a selected family of periodic systems can be simultaneously active.

Railway Theorem III identifies coherent residue tuples with actual witness classes modulo the supercycle.

That gives (M) a precise role: it is the maximum over simultaneities that can actually exist.

## Summary

For periodic active sets,

[
O(t)=\sum_i \chi_i(t),
]

[
M=\max_t O(t),
]

[
\rho=\sum_i \frac{d_i}{P_i},
]

and

[
M\ge\lceil\rho\rceil.
]

If there are (K) objects and at least (X) must remain free,

[
K\ge X+M.
]

The density form

[
K\ge X+\lceil\rho\rceil
]

is a cheap necessary prefilter.

The exact peak requires information about which periodic residue sets can actually coincide. That is the next step in the Railway Theorems.
