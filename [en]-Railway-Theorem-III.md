# Railway Theorem III — the witness space

Railway Theorem III identifies the finite object underlying a periodic simultaneity problem.

Instead of scanning an entire supercycle, one counts the coherent residue tuples that can actually correspond to common times.

![Witness space — active residues through gcd compatibility and CRT to witness classes](https://raw.githubusercontent.com/GeGGe01/chrono-pi/wiki-canonical/wiki/assets/witness-space.svg)

## Two sets

Choose a family $J$ of periodic systems with periods $P_i$ and active residue sets $A_i$.

Set

$$
L_J=\mathrm{lcm}(P_i:i\in J).
$$

Let $C_J$ be the set of coherent active residue tuples:

$$
C_J=\{(a_i): a_i\in A_i,\ a_i\equiv a_j\pmod{\gcd(P_i,P_j)}\text{ for all }i,j\}.
$$

Let $W_J$ be the actual common witnesses modulo the supercycle:

$$
W_J=\{t\in\mathbb Z/L_J: t\bmod P_i\in A_i\text{ for every }i\in J\}.
$$

## The theorem

The map

$$
t\longmapsto (t\bmod P_i)_{i\in J}
$$

is a bijection

$$
W_J\leftrightarrow C_J.
$$

If two times have the same residue modulo every $P_i$, their difference is divisible by $L_J$, so the map is injective.

Every coherent tuple satisfies the generalized CRT compatibility conditions, so it determines one solution class modulo $L_J$; hence the map is surjective. <a name="cite-1"></a>[[1]](#ref-1)

## Counting witnesses

Define

$$
N_J=|C_J|=|W_J|.
$$

Then:

- $N_J=0$: no common simultaneity exists,
- $N_J>0$: exactly $N_J$ witness classes exist per supercycle.

Each class continues as

$$
t=t_0+mL_J,\qquad m\in\mathbb Z.
$$

The mean interval between all witnesses is $L_J/N_J$, but that quotient is not itself generally a new period.

## The search space

A naive algorithm may test every time point in one supercycle.

But $L_J$ can be astronomical.

The theorem shows that the relevant object is instead the active residue sets and their compatibility structure.

The computational difficulty has not disappeared. It has moved from the length of the time axis into the combinatorics of coherent residue choices.

## Triple-π control case

In the specified model, the effective day periods are

$$
146\,097,\quad 106\,310,\quad 1\,205\,300.
$$

The Gregorian period is coprime to the other two, while

$$
\gcd(106310,1205300)=10.
$$

The Hijri and cyclic-Persian residues must therefore also agree modulo $10$.

Under the specified conventions, nine Hijri–Persian pairs survive, and the Gregorian model contributes four compatible residues:

$$
N=4\cdot 9=36.
$$

The common supercycle is

$$
L=1\,872\,020\,381\,597\,100
$$

days.

The exact count $36$ depends on the chosen calendar conventions. The gcd filter is the structural part.

## Relation to Railway Theorems I and II

Railway Theorem II determines which selected systems can have a common witness.

Railway Theorem III counts those witness classes.

Railway Theorem I can then take the maximum over simultaneities that actually exist.


## References and provenance

<a name="ref-1"></a>**[1]** T. M. Apostol, *Introduction to Analytic Number Theory*, Springer, 1976. Congruences and the CRT bijection. [↩](#cite-1)

**[2]** Historical origin: https://www.flashback.org/sp95742595

**[3]** Witness enumeration: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/residue/witness.ts

**[4]** Independent verification: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/residue/verify.ts

---

**Previous:** [Railway Theorem II]([en]-Railway-Theorem-II) · **Next:** [The Flashback Theorem]([en]-The-Flashback-Theorem)
