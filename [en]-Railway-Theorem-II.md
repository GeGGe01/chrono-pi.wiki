# Railway Theorem II — simultaneity

Railway Theorem II characterizes exactly when a selected family of periodic systems can be active at the same time.

Conflict graphs are useful, but they record only pairwise conflicts. They do not remember which residues made those conflicts possible. Exact simultaneity requires the residue structure itself.

## Active residue sets

Let system $i$ have period $P_i$ and active residue set

$$
A_i\subseteq\mathbb Z/P_i.
$$

For a periodic train with phase $\varphi_i$ and dwell time $d_i$, $A_i$ is the set of residues during which that train occupies the station.

Choose a family $J$.

## The theorem

The systems in $J$ can be simultaneously active if and only if one can choose a residue

$$
a_i\in A_i
$$

for every $i\in J$ such that

$$
a_i\equiv a_j
\pmod{\gcd(P_i,P_j)}
$$

for every pair $i,j\in J$.

Once such a tuple exists, the generalized Chinese Remainder Theorem yields a common integer $t$ <a name="cite-1"></a>[[1]](#ref-1) satisfying

$$
t\equiv a_i\pmod{P_i}
$$

for all $i\in J$.

Conversely, if a common time $t$ exists, set

$$
a_i=t\bmod P_i.
$$

All pairwise gcd conditions then follow automatically.

## The quantifier is the point

The requirement is

$$
\exists\ \text{one tuple that works for every pair},
$$

not

$$
\forall\ \text{pairs there exists some pair-specific tuple}.
$$

The latter proves only pairwise conflict.

## The triangle example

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

Every pair overlaps, so the conflict graph is a triangle.

But

$$
\gcd(6,6)=6,
$$

so a true three-way collision must use the same residue modulo $6$.

Here

$$
A\cap B\cap C=\varnothing.
$$

Therefore no triple collision exists.

The conflict graph remembers that every pair can meet. Railway Theorem II remembers which residue would have to support the whole simultaneous event.

## Residue classes and global compatibility

Once one residue class has been selected for each modulus, pairwise gcd compatibility is sufficient for global compatibility by generalized CRT.

The larger active sets $A_i$ do not automatically have that property. One must first find a single globally coherent residue tuple.

This is why a pairwise conflict graph can both overstate and understate the higher-order structure.

## Relation to the Calendar Collision Theorem

For two calendars with periods $P,Q$ and target sets $S,T$, the theorem becomes

$$
\exists a\in S,\ b\in T:
\quad
a\equiv b
\pmod{\gcd(P,Q)}.
$$

That is exactly the Calendar Collision Theorem.

Railway Theorem II is the multi-system form of the same congruence problem.


## References and provenance

<a name="ref-1"></a>**[1]** T. M. Apostol, *Introduction to Analytic Number Theory*, Springer, 1976. Generalized CRT and congruence compatibility. [↩](#cite-1)

**[2]** Historical origin: https://www.flashback.org/sp95735269

**[3]** Relevant implementation: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/residue/crt.ts

---

**Previous:** [Railway Theorem I]([en]-Railway-Theorem-I) · **Next:** [Railway Theorem III]([en]-Railway-Theorem-III)
