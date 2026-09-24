# The Flashback Theorem II — när evigheten blir en cykel

The Flashback Theorem bygger på en enkel separation:

- **exogent tillstånd**: sådant omvärlden bestämmer,
- **endogent tillstånd**: sådant våra egna tidigare val har gjort relevant.

Det svenska ursprungsnamnet är Tibiasatsen.

## Framtidsrelevant tillstånd

Anta att ett system har ett exogent tillstånd $q$.

I ett periodiskt resetproblem kan

$$
q=t\bmod P.
$$

Låt objekt $j$ ha en återstående försöksbudget

$$
r_j\in\{0,1,\ldots,R\}
$$

och eventuellt en cooldown

$$
c_j.
$$

Ett möjligt fullständigt tillstånd är då

$$
s=
(q,r_1,\ldots,r_K,c_1,\ldots,c_K).
$$

Poängen är inte denna specifika kodning.

Poängen är att $s$ ska innehålla **all information som fortfarande kan förändra framtida giltighet**.

Historik som inte längre kan påverka framtiden behöver inte sparas.

## Giltiga val

Låt

$$
E(q,A)=1
$$

betyda att mängden $A$ av objekt är exogent tillåten i omvärldstillstånd $q$.

Objekt kan dessutom vara ogiltiga därför att deras budget är slut eller deras cooldown ännu inte är noll.

Fixera en takt $X$.

En fulltaktsövergång från $s$ till $s'$ består av att välja en mängd

$$
|A|=X
$$

av objekt som alla är giltiga i $s$, och därefter uppdatera hela det framtidsrelevanta tillståndet korrekt.

## Fulltaktsgrafen

Bygg en riktad graf där

- varje nod är ett framtidsrelevant tillstånd,
- varje kant är en fulltaktsövergång.

Övergångar som kräver tomgång finns inte i grafen.

## Självbärande

Ett system är **självbärande vid takt $X$** om det finns en oändlig körning från starttillståndet där exakt $X$ giltiga objekt väljs vid varje tidssteg.

## The Flashback Theorem

Om

1. omvärldens framtidsrelevanta tillstånd har en ändlig representation, och
2. det endogena framtidsrelevanta minnet är ändligt,

då är systemet självbärande vid takt $X$ om och endast om fulltaktsgrafen innehåller en riktad cykel som är nåbar från starttillståndet via enbart fulltaktsövergångar.

## Bevis

Anta först att en självbärande körning finns.

Den ger en oändlig väg i en ändlig graf.

Något tillstånd måste därför återbesökas.

Segmentet mellan två besök i samma tillstånd innehåller en riktad fulltaktscykel, och cykeln är nåbar från starten.

Omvänt, anta att en nåbar fulltaktscykel finns.

Följ först en fulltaktsväg från starttillståndet till cykeln och upprepa sedan cykeln för evigt.

Då erhålls en oändlig fulltaktskörning.

$$
\Box
$$

## Vad som hände med oändligheten

Kalenderkrockssatsen reducerar en oändlig tidsaxel modulo en period.

Tågrälssatsen III reducerar tidsaxeln till ett ändligt vittnesrum av koherenta rester.

The Flashback Theorem lägger till historik, men endast den historik som fortfarande kan påverka framtiden.

Schemat blir

$$
\text{oändlig tid}
\rightarrow
\text{ändligt exogent tillstånd}
+
\text{ändligt endogent minne}
\rightarrow
\text{ändlig fulltaktsgraf}
\rightarrow
\text{nåbar cykel}.
$$

Periodicitet är tillräckligt men inte nödvändigt.

En aperiodisk omvärld kan fortfarande omfattas om dess framtidsrelevanta information genereras av en ändlig automat.

## Tågrälssatsen som förfilter

Låt $M$ vara peak exogenous lockout.

Om totalt $K$ objekt finns och exakt $X$ måste väljas krävs

$$
M\le K-X.
$$

Om

$$
M>K-X
$$

är problemet omöjligt redan statiskt.

Om

$$
M\le K-X
$$

har vi däremot bara visat att tillräckligt många objekt kan vara fria vid varje enskild tidpunkt.

Våra egna val kan fortfarande skapa en framtida dead end.

Det är där The Flashback Theorem tar över.

## Ett litet kontrollfall

Anta

$$
K=4,\quad X=2,\quad R=3,\quad P=5.
$$

Den homogena kapacitetsformeln ger

$$
K_{\min}
=
\max\left(
2,
\left\lceil\frac{2\cdot5}{3}\right\rceil
\right)
=4.
$$

Lägg sedan på ett exogent datumvillkor som ibland blockerar ett objekt.

Två körningar med samma $K,X,R,P$ kan då hamna i olika framtida lägen därför att de förbrukat sina budgetar olika innan lockouten träffar.

Tillståndet måste därför innehålla både $q$ och de återstående budgetarna.

Det är cykeln, inte totalbudgeten, som avgör om processen kan fortsätta för evigt.

## Avgörbar betyder inte billig

Om omvärlden har $|Q|$ tillstånd och objekt $j$ har ett ändligt internt tillståndsrum $Z_j$, kan den raka produktkonstruktionen ha upp till

$$
|Q|\prod_j|Z_j|
$$

tillstånd.

Oändligheten är undanröjd som logiskt problem.

Tillståndsexplosionen finns kvar som algoritmiskt problem.

Hårdheten försvann inte.

Den flyttade igen.

## Avgränsning

Satsen beskriver ett enspelarproblem där schemaläggaren kontrollerar de fria valen.

Om en motståndare väljer delar av omvärldens utveckling uppstår i stället ett spel på en ändlig arena.

Om framtida giltighet kräver obegränsad historik ligger systemet utanför satsens antaganden.

Historiskt original: https://www.flashback.org/sp95761781
