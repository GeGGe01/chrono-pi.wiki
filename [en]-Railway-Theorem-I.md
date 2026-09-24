# Railway Theorem I — capacity and peak lockout

Railway Theorem I addresses the static capacity question:

**How large can simultaneous periodic load become, and how much capacity is required to keep at least $X$ resources free at every instant?**

## Periodic active sets

Let system $i$ have period $P_i$ and active or blocking residue set

$$
B_i\subseteq\mathbb Z/P_i.
$$

Set

$$
d_i=|B_i|.
$$

Define

$$
\chi_i(t)=
\begin{cases}
1, & t\bmod P_i\in B_i,\\
0, & \text{otherwise.}
\end{cases}
$$

The simultaneous load is

$$
O(t)=\sum_i\chi_i(t).
$$

The entire system repeats after the supercycle

$$
L=\mathrm{lcm}(P_1,\ldots,P_n).
$$

One $L$-window therefore contains the complete periodic future.

## Peak lockout

Define

$$
M=\max_t O(t).
$$

If there are $K$ objects in total and at least $X$ must remain free at every time, then

$$
K-O(t)\ge X
$$

for every $t$.

Equivalently,

$$
M\le K-X,
$$

or

$$
K\ge X+M.
$$

Once $M$ is known, this is the exact static capacity condition.

## Density lower bound

System $i$ is active for the fraction

$$
\frac{d_i}{P_i}
$$

of time. Hence mean simultaneous load is

$$
\rho=\sum_i\frac{d_i}{P_i}.
$$

Since the maximum cannot lie below the mean and $M$ is integral,

$$
M\ge\lceil\rho\rceil.
$$

Therefore

$$
K\ge X+\lceil\rho\rceil
$$

is a cheap necessary prefilter.

Density is a lower bound. It does not describe how residue sets can actually coincide.

## Phases as decisions

If the systems have free phases $\varphi$, define

$$
M^*=\min_{\varphi}\max_t O_{\varphi}(t).
$$

Capacity $K-X$ is sufficient exactly when

$$
M^*\le K-X.
$$

This separates measuring a fixed schedule from optimizing phases.

## Flexible capacity and fixed resources are different problems

If each arrival may use any free resource, peak lockout $M$ is the relevant quantity.

If every periodic system must instead return to the same fixed resource on every recurrence, the problem becomes graph coloring.

Construct conflict graph $G$:

- one vertex per periodic system,
- an edge between two systems if they can ever be active simultaneously.

The minimum number of fixed resources is <a name="cite-1"></a>[[1]](#ref-1)

$$
\chi(G),
$$

the chromatic number.

These quantities need not coincide.

## Triangle example

Consider three systems of period $6$:

$$
A=\{0,1,2,3\},
$$

$$
B=\{2,3,4,5\},
$$

$$
C=\{4,5,0,1\}.
$$

Every pair overlaps, so the conflict graph is a triangle:

$$
\chi(G)=3.
$$

Yet exactly two systems are active at every residue modulo $6$:

$$
M=2.
$$

Flexible capacity can therefore require two resources while fixed resource identities require three.

## Why density is not enough

Two instances can have the same $\rho$ and different $M$ because periods and active residues align differently.

This is where gcd and CRT structure become necessary.

Railway Theorem I gives the capacity condition. Railway Theorem II determines which systems can actually be simultaneous. Railway Theorem III describes and counts their witness classes.

## References and provenance

<a name="ref-1"></a>**[1]** D. B. West, *Introduction to Graph Theory*, 2nd ed., Prentice Hall, 2001. Conflict graphs and chromatic number. [↩](#cite-1)

**[2]** Historical origin: https://www.flashback.org/sp95456759

**[3]** Prior-art discussion attached to the original: https://www.flashback.org/sp95742623

**[4]** Operationalization of periods/residues: https://github.com/GeGGe01/chrono-pi

---

**Previous:** [Calendar Collision Theorem]([en]-Calendar-Collision-Theorem) · **Next:** [Railway Theorem II]([en]-Railway-Theorem-II)
