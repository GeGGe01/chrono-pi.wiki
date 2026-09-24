# The Flashback Theorem — Tibiasatsen

Det svenska ursprungsnamnet är **Tibiasatsen**. Det engelska namnet är **The Flashback Theorem**.

Satsen beskriver återanvändning i system där våra egna val kan förändra framtida möjligheter. Kalenderkrockssatsen reducerar tid med periodicitet. Tågrälssatsen reducerar simultanitet med koherenta resttupeler. The Flashback Theorem reducerar **historik** genom framtidsekvivalens.

## Homogent återanvändningsproblem

Anta $K$ distinkta objekt. Vid varje tidssteg ska exakt $X$ olika objekt väljas. Varje objekt får användas högst $R$ gånger under varje fönster om $P$ steg.

Eftersom ett objekt högst kan väljas en gång per steg är den effektiva budgeten

$$
R'=\min(R,P).
$$

Under $P$ steg krävs $XP$ användningar och populationen kan leverera högst $KR'$. Därför krävs

$$
KR'\ge XP
$$

och

$$
K\ge X.
$$

Dessa villkor är också tillräckliga. Numrera objekten $0,\ldots,K-1$ och välj vid steg $t$

$$
tX,tX+1,\ldots,tX+X-1\pmod K.
$$

Över varje $P$ konsekutiva steg fördelas exakt $XP$ val så jämnt som möjligt modulo $K$. Därmed fås den exakta gränsen

$$
K_{\min}=\max\{X,\lceil XP/\min(R,P)\rceil\}.
$$

Samma konstruktion fungerar för rullande $P$-fönster.

## Heterogena återkomsttider

Låt objekt $j$ kräva minst $P_j$ steg mellan användningar. Objektets långsiktiga kapacitet är då högst $1/P_j$ användningar per steg, så ett nödvändigt densitetsvillkor är

$$
\sum_j\frac1{P_j}\ge X.
$$

Vid kritisk densitet,

$$
\sum_j\frac1{P_j}=X,
$$

finns ingen långsiktig slack. Då reduceras en fulltaktsloop efter en ändlig transient till ett exact $X$-cover av heltalen med restklasser.

Detta specialfall ligger nära litteraturen om exact covering systems och Pinwheel Covering. <a name="cite-3"></a>[[3]](#ref-3)<a name="cite-4"></a>[[4]](#ref-4)

## Exogent och endogent tillstånd

**Exogent tillstånd** $q$ bestäms av omvärlden: kalenderläge, datumlockout eller annan given regel.

**Endogent tillstånd** $z$ skapas av våra egna tidigare val: återstående försök, cooldowns, förbrukade resurser eller annan historik som fortfarande begränsar framtiden.

Det fullständiga framtidsrelevanta tillståndet skrivs

$$
s=(q,z).
$$

Poängen är att $s$ ska innehålla **all och endast information som fortfarande kan ändra framtida giltighet**.

## Fulltaktsgrafen

Fixera takt $X$.

Bygg en riktad graf där varje nod är ett framtidsrelevant tillstånd $s$ och varje kant motsvarar en giltig övergång där exakt $X$ objekt väljs.

Övergångar som kräver tomgång finns inte i grafen.

Ett system är **självbärande vid takt $X$** om det finns en oändlig körning från starttillståndet där exakt $X$ giltiga val görs vid varje steg.

## The Flashback Theorem

Om

1. omvärldens framtidsrelevanta tillstånd har en ändlig representation, och
2. det endogena framtidsrelevanta minnet är ändligt,

då är systemet självbärande vid takt $X$ om och endast om fulltaktsgrafen innehåller en riktad cykel som är nåbar från starttillståndet via enbart fulltaktsövergångar. <a name="cite-1"></a>[[1]](#ref-1)

![The Flashback Theorem — en nåbar fulltaktscykel i det framtidsrelevanta tillståndsrummet](https://raw.githubusercontent.com/GeGGe01/chrono-pi/wiki-canonical/wiki/assets/flashback-cycle.svg)

### Bevis

En självbärande körning ger en oändlig väg i en ändlig graf. Något tillstånd måste därför återkomma. Segmentet mellan två förekomster innehåller en nåbar riktad fulltaktscykel.

Omvänt: finns en nåbar fulltaktscykel, följ en fulltaktsväg till cykeln och upprepa den för evigt.

$$
\Box
$$

## Varför det heter Flashback

Tiden går inte bakåt. Det som återkommer är problemet.

När hela det framtidsrelevanta tillståndet återkommer har systemet samma möjliga framtid igen:

$$
\text{samma framtidsrelevanta tillstånd}
\Rightarrow
\text{samma framtida problem}.
$$

Historien som ledde dit får kastas om den inte längre kan påverka framtiden.

## Frö är inte minne

Historiska data är inte automatiskt endogent state.

Ett frö bestämmer en körning. Ett minne förändrar vilka övergångar som är tillåtna senare.

I chrono-pis Reckoning-lager används mergefakta som deterministiska parametrar för ett bundet sökfönster. Samma mergebeskrivning ger samma sökning, men resultatet från merge $n$ begränsar inte automatiskt merge $n+1$.

Reckoning är därför ett kontrollfall för gränsen mellan parameterisering och faktiskt dynamiskt minne.

## Falska flashbacks

Om en framtidsrelevant koordinat utelämnas kan två tillstånd felaktigt kollapsa till samma state trots olika framtider. Det är en **falsk flashback**.

Det motsatta felet är att bära med irrelevant historik. Då kan tillståndsrummet bli så detaljerat att framtidsekvivalenta lägen aldrig identifieras som samma.

> Bevara all och endast framtidsrelevant information.

## Samma state under samma semantik

Låt $\sigma$ beteckna regelverket: kalenderdefinitioner, läsregler, versioner och annan övergångssemantik.

Återanvändning gäller egentligen paret

$$
(s,\sigma).
$$

Samma interna state under två olika regelversioner är inte nödvändigtvis samma framtida problem.

Append-only-versionering fungerar därför som korrekthetsmekanism: gamla resultat behåller sin betydelse under sin gamla semantik, medan ändrade regler skapar en ny sökrymd.

## Kopplingen till Tågrälssatsen

Låt $M$ vara peak exogenous lockout.

Om $K$ objekt finns och exakt $X$ måste kunna väljas krävs

$$
M\le K-X.
$$

Detta är ett statiskt förfilter. Om olikheten fallerar är systemet omöjligt redan innan endogent minne analyseras.

Om den håller kan egna val fortfarande skapa ett framtida dead end. Där börjar The Flashback Theorem.

## Avgörbarhet och tillståndsexplosion

Om omvärlden har $|Q|$ tillstånd och objekt $j$ har ändligt internt tillståndsrum $Z_j$, kan den raka produktkonstruktionen ha upp till

$$
|Q|\prod_j|Z_j|
$$

tillstånd.

Oändligheten är undanröjd som logiskt problem, men tillståndsexplosionen finns kvar som algoritmiskt problem. När grafen är explicit kan cykliska starkt sammanhängande komponenter hittas med standardalgoritmer. <a name="cite-2"></a>[[2]](#ref-2)

Hårdheten försvann inte. Den flyttade igen.

## Operationalisering i chrono-pi

Den statiska CRT-kärnan innehåller en enkel variant av principen: olika sökvägar som reducerar till samma kanoniska kongruensklass behöver inte fortsätta som separata framtider.

Det är inte den fulla dynamiska satsen, eftersom kalenderträffar inte förbrukas och kärnan saknar endogent minne. Det är avsiktligt: modellen ska kunna säga både var den gäller och var den inte behövs.

### Kodreferenser

- CRT och deduplicering: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/residue/crt.ts
- Reckoning: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/reckon/reckon.ts
- Fortunes: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/reckon/fortunes.ts

## Prior art och referenser

<a name="ref-1"></a>**[1]** C. Baier & J.-P. Katoen, *Principles of Model Checking*, MIT Press, 2008. Finite-state transition systems, reachability och liveness. [↩](#cite-1)

<a name="ref-2"></a>**[2]** R. Tarjan, “Depth-First Search and Linear Graph Algorithms”, *SIAM Journal on Computing* 1(2), 1972, 146–160. DOI: 10.1137/0201010. [↩](#cite-2)

<a name="ref-3"></a>**[3]** M. A. Berger, A. Felzenbaum & A. S. Fraenkel, “Lattice parallelotopes and disjoint covering systems”, *Discrete Mathematics* 65(1), 1987, 23–46. [↩](#cite-3)

<a name="ref-4"></a>**[4]** A. Kawamura & Y. Kobayashi, “A Computer-Assisted Proof of the Optimal Density Bound for Pinwheel Covering”, ESA 2026, LIPIcs 388, Article 83. DOI: 10.4230/LIPIcs.ESA.2026.83. [↩](#cite-4)

**[5]** Y. Kobayashi, B. Lin & J. Swernofsky, “Hardness and fixed parameter tractability for pinwheel scheduling problems”, *Theoretical Computer Science* 1077 (2026), 115998.

**[6]** Historiska original: https://www.flashback.org/sp95761587 , https://www.flashback.org/sp95761781 , https://www.flashback.org/sp95794353

### Avgränsning

Den abstrakta ändlighetsreduktionen är ett standardfaktum om ändliga riktade grafer och finite-state systems. Det egna anspråket här är modelleringen och kopplingen mellan periodisk sökning, återanvändning, framtidsrelevant state och chrono-pis implementation.

---

**Föregående:** [Tågrälssatsen III]([sv]-Tågrälssatsen-III) · **Tillbaka:** [[sv] Home]([sv]-Home)
