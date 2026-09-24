# The Calendar Collision Theorem

The Calendar Collision Theorem characterizes when two periodic calendar systems can display the same target pattern on the same absolute day.

A calendar is treated here as a deterministic function on a shared time axis. When both the calendar and the reading rule are periodic, the problem reduces to integer arithmetic.

## Periods and active residues

Let calendar A have period $P$ days and calendar B period $Q$ days.

Let

$$
S\subseteq \mathbb Z/P
$$

be the residues on which A displays the target pattern, and let

$$
T\subseteq \mathbb Z/Q
$$

be the corresponding set for B.

Set

$$
d=\gcd(P,Q)
$$

and

$$
L=\mathrm{lcm}(P,Q).
$$

## The theorem

A collision exists if and only if there are $a\in S$ and $b\in T$ such that

$$
a\equiv b\pmod d.
$$

This is exactly the compatibility condition in the generalized Chinese Remainder Theorem. <a name="cite-1"></a>[[1]](#ref-1)

Every compatible pair $(a,b)$ determines one witness class modulo $L$:

$$
t\equiv t_0\pmod L.
$$

If $d=1$, every pair is compatible. A collision is then guaranteed and the number of witness classes per supercycle is

$$
N=|S|\cdot |T|.
$$

In general,

$$
N=
|\{(a,b)\in S\times T:\ a\equiv b\pmod d\}|.
$$

## Bézout's identity

The same condition can be written as a linear Diophantine equation.

Two selected residues can meet when their offset $C$ can be expressed as

$$
Px-Qy=C
$$

for integers $x,y$.

Bézout's identity states that this is possible exactly when [[1]](#ref-1)

$$
\gcd(P,Q)\mid C.
$$

If the periods are coprime, every integer offset is reachable.

## Supercycle, count, and mean interval

Three quantities must be kept separate:

- $L$: the supercycle length,
- $N$: the number of witness classes in that supercycle,
- $L/N$: the mean interval between all witnesses.

The quotient $L/N$ is not generally a new period.

Each individual witness class, however, repeats exactly as

$$
t=t_0+mL,\qquad m\in\mathbb Z.
$$

## Gregorian and tabular Hijri example

For the specified π-reading model, the effective day periods are <a name="cite-2"></a>[[2]](#ref-2)

$$
P_G=146\,097
$$

for Gregorian and

$$
P_H=106\,310
$$

for tabular Hijri.

They are coprime:

$$
\gcd(P_G,P_H)=1.
$$

The Gregorian model contributes four relevant active residues and the tabular Hijri model three, so there are

$$
N=4\cdot 3=12
$$

double-π witness classes per common supercycle.

One explicit witness in this model is Gregorian

$$
14\ \text{March}\ 2\,197\,415\ \text{CE},
$$

the same absolute day as

$$
14\ \text{Rabi' al-awwal}\ 2\,264\,215\ \text{AH}.
$$

The significance is not the spectacular year number but that the day is an explicit, independently checkable witness.

## More than two systems

For several periodic systems, one may not simply multiply the sizes of all active residue sets.

One must choose a single residue tuple $(a_i)$ satisfying

$$
a_i\equiv a_j
\pmod{\gcd(P_i,P_j)}
$$

for every pair $i,j$.

This is the form developed further in Railway Theorem II.

The Calendar Collision Theorem is therefore the two-system case of a more general simultaneity problem.


## References and provenance

<a name="ref-1"></a>**[1]** T. M. Apostol, *Introduction to Analytic Number Theory*, Springer, 1976. Congruences, Bézout's identity, and CRT. [↩](#cite-1)

<a name="ref-2"></a>**[2]** E. M. Reingold & N. Dershowitz, *Calendrical Calculations: The Ultimate Edition*, Cambridge University Press, 2018. [↩](#cite-2)

**[3]** Historical origins: https://www.flashback.org/sp95159861 and https://www.flashback.org/sp95160335

**[4]** CRT implementation: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/residue/crt.ts

**[5]** Gear compilation: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/residue/compile.ts

---

**Previous:** [Perfect π-days]([en]-Perfect-π-days) · **Next:** [Railway Theorem I]([en]-Railway-Theorem-I)
