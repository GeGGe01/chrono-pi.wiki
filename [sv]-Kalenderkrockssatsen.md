# Kalenderkrockssatsen

Kalenderkrockssatsen beskriver när två periodiska kalendersystem kan ge samma målmönster på samma absoluta dygn.

En kalender är här inte en sannolikhetsmodell utan en deterministisk funktion på en gemensam tidsaxel. När kalendern och läsregeln är periodiska kan problemet reduceras till heltalsaritmetik.

## Perioder och aktiva rester

Låt kalender A ha period $P$ dygn och kalender B period $Q$ dygn.

Låt

$$
S\subseteq \mathbb Z/P
$$

vara de rester där kalender A visar målmönstret, och

$$
T\subseteq \mathbb Z/Q
$$

motsvarande mängd för kalender B.

För en perfekt π-dag kan målmönstret exempelvis vara att datumfälten läses som

$$
3,14,15.
$$

Sätt

$$
d=\gcd(P,Q)
$$

och

$$
L=\mathrm{lcm}(P,Q).
$$

## Satsen

En krock finns om och endast om det finns $a\in S$ och $b\in T$ sådana att

$$
a\equiv b\pmod d.
$$

Detta är exakt kompatibilitetsvillkoret i den generaliserade kinesiska restsatsen. <a name="cite-1"></a>[[1]](#ref-1)

För varje kompatibelt par $(a,b)$ finns en entydig vittnesklass modulo $L$:

$$
t\equiv t_0\pmod L.
$$

Om $d=1$ är alla par kompatibla. Då är en krock garanterad och antalet vittnesklasser per supercykel är

$$
N=|S|\cdot |T|.
$$

I det allmänna fallet är

$$
N=
|\{(a,b)\in S\times T:\ a\equiv b\pmod d\}|.
$$

## Bézouts identitet

Samma villkor kan skrivas som en diofantisk ekvation.

Två valda rester kan mötas om en skillnad $C$ kan skrivas som

$$
Px-Qy=C
$$

för heltal $x,y$.

Bézouts identitet säger att detta är möjligt om och endast om [[1]](#ref-1)

$$
\gcd(P,Q)\mid C.
$$

När perioderna är relativt prima är gcd lika med ett och varje heltal $C$ är möjligt.

Kugghjulsbilden är därför bokstavlig nog för att vara användbar: perioderna anger hjulens storlek, restmängderna vilka kuggar som är markerade och gcd avgör vilka markeringar som över huvud taget kan mötas.

## Supercykel, antal och medelintervall

Tre storheter ska hållas isär:

- $L$: supercykelns längd,
- $N$: antalet vittnesklasser i supercykeln,
- $L/N$: medelintervallet mellan alla vittnen.

$L/N$ är inte i allmänhet en ny period.

Varje enskild vittnesklass återkommer däremot exakt som

$$
t=t_0+mL,\qquad m\in\mathbb Z.
$$

## Gregoriansk och tabulär Hijri

I den specificerade modellen används den gregorianska 400-årscykeln och den tabulära Hijri-kalenderns effektiva mönsterperiod för ett tvåsiffrigt årtal. <a name="cite-2"></a>[[2]](#ref-2)

För π-läsningen med årtal som slutar på 15 är de effektiva dygnsperioderna

$$
P_G=146\,097
$$

och

$$
P_H=106\,310.
$$

De är relativt prima:

$$
\gcd(P_G,P_H)=1.
$$

Den gregorianska modellen bidrar fyra relevanta målrester och den tabulära Hijri-modellen tre. Därför finns

$$
N=4\cdot 3=12
$$

dubbel-π-klasser per gemensam supercykel.

Ett explicit vittne i modellen är

$$
14\ \text{mars}\ 2\,197\,415\ \text{e.Kr.}
$$

samma absoluta dygn som

$$
14\ \text{Rabi' al-awwal}\ 2\,264\,215\ \text{AH}.
$$

Det viktiga är inte det stora årtalet utan att vittnet kan verifieras direkt mot båda kalenderalgoritmerna.

## Fler än två system

För flera periodiska system räcker inte en rå produkt av antalet aktiva rester.

Man måste välja en och samma resttupel

$$
(a_i)
$$

så att

$$
a_i\equiv a_j
\pmod{\gcd(P_i,P_j)}
$$

för alla par $i,j$.

Detta är den form som senare blir Tågrälssatsen II.

Kalenderkrockssatsen är alltså tvåsystems-fallet av ett mer generellt simultanitetsproblem.

## Sammanfattning

Perioden säger hur långt kugghjulet är.

Restmängden säger vilka kuggar som är markerade.

Gcd säger vilka markerade kuggar som kan mötas.

Generaliserad CRT konstruerar själva vittnesklassen.

Och när vittnesklassen väl är känd behöver tiden inte skannas dag för dag.


## Referenser och proveniens

<a name="ref-1"></a>**[1]** T. M. Apostol, *Introduction to Analytic Number Theory*, Springer, 1976. Kongruenser, Bézouts identitet och CRT. [↩](#cite-1)

<a name="ref-2"></a>**[2]** E. M. Reingold & N. Dershowitz, *Calendrical Calculations: The Ultimate Edition*, Cambridge University Press, 2018. [↩](#cite-2)

**[3]** Historiska original: https://www.flashback.org/sp95159861 och https://www.flashback.org/sp95160335

**[4]** CRT-implementation: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/residue/crt.ts

**[5]** Gear-kompilering: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/residue/compile.ts

---

**Föregående:** [Perfekta π-dagar]([sv]-Perfekta-π-dagar) · **Nästa:** [Tågrälssatsen I]([sv]-Tågrälssatsen-I)
