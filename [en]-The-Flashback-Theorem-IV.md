# The Flashback Theorem IV — same future, not same appearance

The formal theorem states that an infinite full-rate run in a finite future-relevant state space is equivalent to a reachable full-rate cycle.

The operational question is harder:

**When are two states actually the same?**

This page develops that side of the Flashback Theorem.

There was no separately published Part III in the historical Flashback sequence; this page corresponds to the published Part IV, rewritten canonically.

## Future equivalence

Two situations may reuse the same solution only when they define the same future problem.

The same date or the same visible phase is not enough.

A future-relevant state must capture the same

- rules,
- remaining resources,
- cooldowns,
- permitted next actions,
- state-transition semantics.

That is the meaning of a flashback:

$$
\text{same future-relevant state}
\Rightarrow
\text{same future problem}.
$$

The history leading there can be discarded if it can no longer affect the future.

## A seed is not memory

Historical input and endogenous memory are not the same thing.

A seed selects a run.

Memory changes what is allowed in the next run.

In chrono-pi's Reckoning layer, merge facts deterministically select a bounded search window. The same merge description yields the same search.

But the result of merge $n$ does not automatically alter what merge $n+1$ is allowed to do.

That is parameterization, not persistent game state.

A genuine endogenous $z$ requires previous outcomes to constrain future transitions.

Cooldowns, depleted resources, or a persistent frontier are examples.

## False flashbacks

If a future-relevant field is omitted, two states may collapse even though their futures differ.

That is a **false flashback**.

The opposite mistake also exists.

If irrelevant history is retained forever, the state representation may become so detailed that future-equivalent situations never merge.

The practical rule is:

> Preserve all and only future-relevant information.

## Same state under the same semantics

Internal state alone is not enough.

Let $\sigma$ denote the search semantics: calendar definitions, conventions, rule versions, and anything else that determines legal future transitions.

Reuse should therefore be a property of

$$
(s,\sigma),
$$

not of $s$ alone.

If $\sigma$ changes, an old solution is not automatically a solution to the new future.

Operational rule:

> A flashback is valid only between future-equivalent states under the same semantics.

## Append-only as a correctness mechanism

An append-only rulebook is therefore more than presentation.

Adding a calendar, date ordering, or eligibility rule changes the space of possible futures.

Old results remain historically valid under their old rule version, while the new search space must be evaluated under the new semantics.

Versioning makes arbitrariness explicit instead of retroactive.

## JDN as the truth axis

In the calendar layer, JDN is the absolute axis.

Calendar dates are different readings of the same absolute day.

A Gregorian date may be used as a display anchor, but the anchor is not the underlying truth.

The shared absolute day is.

## Static flashback in the calendar core

The deterministic CRT core already contains a small static version of the principle.

If different search paths reduce to the same canonical congruence class

$$
t\equiv r\pmod L,
$$

the continuation from that class needs to be solved only once.

Different histories have reduced to the same future-relevant mathematical state.

This is not yet the full dynamic theorem because witnesses are not consumed and the calendar core does not create endogenous memory.

It is the same reduction principle in a simpler setting.

## Reckoning as a control case

Reckoning uses merge facts as deterministic input to a bounded search.

SHA, timestamp, additions, deletions, commit count, and versioned rules influence which window is searched.

This makes the game reproducible, but does not by itself create a persistent dynamic state between merges.

The theorem should not be forced into a component that does not require it.

That is part of the operational test: the model must be able to say both **this is where I apply** and **this is where I do not**.

## Short form

The Calendar Collision Theorem quotients time by periodicity.

The Railway Theorems quotient simultaneity by coherent residue tuples.

The Flashback Theorem quotients history by future equivalence.

Common principle:

> Never skip the search space. Just do not solve the same future twice.

## Operational references

Static CRT reduction:

https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/residue/crt.ts

Reckoning core:

https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/reckon/reckon.ts

Fortunes:

https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/reckon/fortunes.ts
