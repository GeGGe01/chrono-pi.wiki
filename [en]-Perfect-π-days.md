# Perfect π-days — introduction

Chrono-pi starts from a simple but easily misunderstood object: **an absolute day which, under a predeclared calendar reading, yields a digit sequence matching π**.

This is not a claim that a date “is” π. It is a claim about a specified representation.

## Absolute day and calendar reading

Let $j$ be a day on the Julian Day Number axis, JDN.

A calendar reader $C$ returns date fields:

$$
C(j)=(\text{year},\text{month},\text{day}).
$$

A reading rule $R$ specifies which fields are used, in which order, and at what widths.

A day is a π-hit under $(C,R)$ when the resulting digit string matches the chosen prefix of π.

## Definition — perfect π-day

A **perfect π-day** is an absolute day $j$ that is a π-hit under an explicitly specified combination of:

- calendar,
- field order,
- field widths,
- permitted calendar conversion,
- number of π digits required.

The rules must be fixed before the search. Otherwise the representation can be changed until a desired result appears.

## JDN is the truth axis

The same JDN can have different date labels in different calendars.

Two calendar hits can therefore differ textually while referring to the same absolute day. Chrono-pi treats calendars as readings on top of JDN, not as separate time axes. <a name="cite-1"></a>[[1]](#ref-1)

## From dates to periodicity

When a calendar reading is periodic, the future need not be scanned day by day.

Hits for a fixed calendar and reading rule can be represented as active residue classes modulo a period:

$$
A\subseteq\mathbb Z/P.
$$

The mathematical question becomes:

> Which residue classes contain hits, and when can several such residues describe the same absolute day?

The second question is answered by the Calendar Collision Theorem.

## A hit is not a ranking

Single, double, and triple hits are properties of an absolute day under a stated rule set.

They are not value judgments. A day has more simultaneous readings, not higher mathematical status.

## References and provenance

<a name="ref-1"></a>**[1]** E. M. Reingold & N. Dershowitz, *Calendrical Calculations: The Ultimate Edition*, Cambridge University Press, 2018. [↩](#cite-1)

**[2]** Historical origin: https://www.flashback.org/sp95150062

**[3]** Implementation and reading rules: https://github.com/GeGGe01/chrono-pi

---

**Next:** [Calendar Collision Theorem]([en]-Calendar-Collision-Theorem)
