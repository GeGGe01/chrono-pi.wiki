# Chrono-pi — matematiken

Detta är den kanoniska, renskrivna versionen av matematiken bakom chrono-pi.

Flashback-inläggen är historiska original. De sätter ett golv: de visar hur idéerna växte fram, inklusive äldre formuleringar, självkorrigeringar och forumton. <a name="cite-4"></a>[[4]](#ref-4) Wikin är däremot **Source of Truth** för den nuvarande matematiska modellen. Här skrivs korrigerade resultat direkt i slutlig form, etablerad prior art anges öppet och implementationen används som operationaliseringsbevis. <a name="cite-5"></a>[[5]](#ref-5)

## Introduktion — perfekta π-dagar

**Perfekta π-dagar** definierar problemet: ett absolut dygn läses genom en specificerad kalender och en specificerad datumregel. En träff uppstår när den resulterande sifferföljden matchar den valda prefixföljden av π.

Det gemensamma objektet är JDN. Kalenderdatum är olika läsningar av samma absoluta dygn. <a name="cite-1"></a>[[1]](#ref-1)

## Sats 1 — Kalenderkrockssatsen

**Kalenderkrockssatsen** beskriver när två eller flera periodiska kalenderläsningar kan träffa samtidigt.

Kärnan är:

- perioder,
- aktiva restmängder,
- gcd-kompatibilitet,
- Bézouts identitet,
- generaliserade kinesiska restsatsen,
- vittnesklasser modulo supercykeln.

Flera kalendrar behandlas på samma sida. Det är samma sats med fler koordinater, inte en separat sats.

## Satser 2–4 — Tågrälssatsen I–III

Tågrälssatsen är den del som faktiskt består av tre olika satser.

1. **Tågrälssatsen I — kapacitet och peak lockout**
   Relationen mellan samtidig belastning, densitetsgolv och nödvändig kapacitet.

2. **Tågrälssatsen II — simultanitet**
   Exakt när en vald mängd periodiska system kan vara aktiva samtidigt.

3. **Tågrälssatsen III — vittnesrummet**
   Bijectionen mellan koherenta resttupeler och faktiska vittnesklasser modulo supercykeln.

## Sats 5 — The Flashback Theorem

Det svenska ursprungsnamnet är **Tibiasatsen**. Det engelska namnet är **The Flashback Theorem**.

Satsen behandlar det som saknas i den rena kalenderkärnan: endogent minne.

Om all information som fortfarande kan påverka framtiden kan representeras i ett ändligt tillstånd, reduceras frågan om en oändlig fulltaktskörning till frågan om en nåbar fulltaktscykel i en ändlig riktad graf. <a name="cite-2"></a>[[2]](#ref-2)

Den kanoniska sidan samlar därför:

- återanvändning och försöksbudget,
- exogent och endogent tillstånd,
- fulltaktsgrafen,
- ändlighetsreduktionen,
- framtidsekvivalens,
- falska flashbacks,
- semantisk versionering,
- operationaliseringen i chrono-pi.

## Läsordning

1. [Perfekta π-dagar]([sv]-Perfekta-π-dagar)
2. [Kalenderkrockssatsen]([sv]-Kalenderkrockssatsen)
3. [Tågrälssatsen I]([sv]-Tågrälssatsen-I)
4. [Tågrälssatsen II]([sv]-Tågrälssatsen-II)
5. [Tågrälssatsen III]([sv]-Tågrälssatsen-III)
6. [The Flashback Theorem]([sv]-The-Flashback-Theorem)

## Redaktionsprinciper

- Wikin är SoT; Flashback är historisk proveniens.
- Korrigerade resultat skrivs direkt i slutlig form.
- Självkorrigeringar behålls inte som dramaturgi.
- Varje sats skiljer egna definitioner/resultat från etablerad prior art.
- Kalenderkonventioner och modellval görs explicita.
- Exempel får vara levande, men texten ska kunna citeras utanför forumkontext.
- Kodreferenser används som operationaliseringsbevis, inte som ersättning för matematiken.
- En ny regelversion innebär ny semantik; tidigare resultat återanvänds inte automatiskt under ändrade regler.

## Referenser och proveniens

<a name="ref-1"></a>**[1]** N. Dershowitz & E. M. Reingold, *Calendrical Calculations*, Cambridge University Press. Standardreferens för algoritmiska kalenderrepresentationer. [↩](#cite-1)

<a name="ref-2"></a>**[2]** C. Baier & J.-P. Katoen, *Principles of Model Checking*, MIT Press, 2008. Ändliga transition systems och liveness. [↩](#cite-2)

**[3]** R. Tarjan, “Depth-First Search and Linear Graph Algorithms”, *SIAM Journal on Computing* 1(2), 1972, 146–160.

<a name="ref-4"></a>**[4]** Historiska Flashback-inlägg länkas från respektive satsida. [↩](#cite-4)

<a name="ref-5"></a>**[5]** Implementation: https://github.com/GeGGe01/chrono-pi [↩](#cite-5)
