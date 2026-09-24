# The Flashback Theorem I — från återanvändning till tillstånd

Det svenska ursprungsnamnet är **Tibiasatsen**.

Utgångsproblemet är enkelt att formulera: en ändlig mängd objekt ska återanvändas i en process med fast takt, men varje användning kan göra objektet tillfälligt otillgängligt.

Det centrala är därför inte bara hur många objekt som finns, utan **vad som gör ett använt objekt tillgängligt igen**.

## R användningar under P steg

Anta att det finns $K$ distinkta objekt.

Vid varje tidssteg ska exakt $X$ olika objekt väljas.

Varje objekt får användas högst $R$ gånger under varje fönster om $P$ steg.

Eftersom samma objekt högst kan väljas en gång per tidssteg är den verkliga maximala budgeten

$$
R'=\min(R,P).
$$

Under $P$ steg måste processen göra

$$
XP
$$

användningar.

Populationen kan högst leverera

$$
KR'
$$

användningar.

Därför krävs

$$
KR'\ge XP
$$

och dessutom

$$
K\ge X,
$$

eftersom de $X$ valen inom ett steg måste vara olika objekt.

## Exakt gräns

De två villkoren är också tillräckliga.

Numrera objekten

$$
0,1,\ldots,K-1.
$$

Vid steg $t$, välj

$$
tX,tX+1,\ldots,tX+X-1
\pmod K.
$$

Över vilka $P$ steg som helst görs exakt $XP$ val. Dessa motsvarar $XP$ konsekutiva heltal modulo $K$, så varje objekt träffas antingen

$$
\left\lfloor \frac{XP}{K}\right\rfloor
$$

eller

$$
\left\lceil \frac{XP}{K}\right\rceil
$$

gånger.

Ur

$$
KR'\ge XP
$$

följer

$$
\left\lceil \frac{XP}{K}\right\rceil\le R'.
$$

Ingen budget överskrids.

Alltså är den exakta minsta populationen

$$
K_{\min}
=
\max\left(
X,
\left\lceil
\frac{XP}{\min(R,P)}
\right\rceil
\right).
$$

För $R=1$ fås

$$
K_{\min}=XP.
$$

För tre försök och $P\ge3$:

$$
K_{\min}
=
\max\left(
X,
\left\lceil \frac{XP}{3}\right\rceil
\right).
$$

Samma konstruktion fungerar även för den starkare rullande regeln "högst $R$ användningar i varje $P$-fönster".

## När objekten får egna klockor

Anta nu att objekt $j$ behöver vänta minst $P_j$ steg mellan två användningar.

Långsiktigt kan objekt $j$ då bidra med högst

$$
\frac1{P_j}
$$

användningar per steg.

För att hålla total takt $X$ krävs därför

$$
\sum_j\frac1{P_j}\ge X.
$$

Detta är nödvändigt, men inte tillräckligt.

Medelkapaciteten säger hur mycket arbete som finns i genomsnitt. Den säger inte om arbetet kan placeras i tiden utan kollisioner.

## Kritisk densitet

Det mest rigida fallet är

$$
\sum_j\frac1{P_j}=X.
$$

Här finns ingen långsiktig slack.

I en självbärande fulltaktskörning kan bara ändligt många mellanrum vara längre än sina respektive minimiavstånd. Inget objekt kan heller falla ur permanent, eftersom total kapacitet då blir mindre än $X$.

Efter en ändlig transient måste varje objekt därför återkomma exakt periodiskt:

$$
t\equiv r_j\pmod{P_j}.
$$

Kritisk full takt reduceras då till ett exakt täckningsproblem:

> En kritisk återkomstloop finns om och endast om perioderna kan förses med restklasser som bildar en exact $X$-cover av heltalen.

Omvändningen är direkt: den exakta täckningen talar om exakt vilka $X$ objekt som ska användas i varje steg.

## Densitet kan säga ja när geometrin säger nej

För

$$
X=1,\qquad P=\{2,3,6\}
$$

gäller

$$
\frac12+\frac13+\frac16=1.
$$

Medelkapaciteten är alltså exakt tillräcklig.

Ändå finns ingen fullständig loop.

Restklassgeometrin tillåter ingen exakt täckning med dessa perioder.

Detta placerar problemet nära etablerad litteratur om **Pinwheel Covering** och **exact covering systems**: kapacitet och aritmetisk placerbarhet är två olika frågor.

## Exogena spärrar

Återkomsttaket ovan är endogent: spärren uppstår genom våra egna val.

Ett annat fall är att objekt redan från början har givna periodiska lockouter.

Låt objekt $i$ vara blockerat på en mängd

$$
B_i\subseteq\mathbb Z/P_i,
$$

med

$$
d_i=|B_i|.
$$

Definiera

$$
O(t)=\sum_i \chi_i(t),
$$

där $\chi_i(t)=1$ när objekt $i$ är blockerat.

Då är

$$
M=\max_t O(t)
$$

peak lockout.

Om totalt $K$ objekt finns och exakt $X$ måste kunna väljas krävs

$$
M\le K-X.
$$

Här får Tågrälssatsen I ett nytt jobb: den fungerar som statiskt kapacitetstest innan den dynamiska återanvändningen analyseras.

## Varför detta leder till The Flashback Theorem

Så länge alla objekt är identiska kan kapaciteten beskrivas med en sluten formel.

När objekten får olika klockor, exogena blockeringar och historikberoende spärrar räcker inte längre en enda totalsumma.

Då måste själva framtidsrelevanta tillståndet modelleras.

Det är övergången till The Flashback Theorem II.

Historiskt original: https://www.flashback.org/sp95761587
