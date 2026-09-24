# Tågrälssatsen I — kapacitet och peak lockout

Tågrälssatsen I behandlar den statiska kapacitetsfrågan:

**Hur stor samtidig belastning kan periodiska system skapa, och vilken kapacitet krävs för att alltid ha minst $X$ fria resurser?**

## Periodiska aktiva mängder

Låt system $i$ ha period $P_i$ och aktiv eller blockerande restmängd

$$
B_i\subseteq\mathbb Z/P_i.
$$

Sätt

$$
d_i=|B_i|.
$$

Definiera indikatorn

$$
\chi_i(t)=
\begin{cases}
1, & t\bmod P_i\in B_i,\\
0, & \text{annars.}
\end{cases}
$$

Den samtidiga beläggningen är

$$
O(t)=\sum_i\chi_i(t).
$$

Alla system tillsammans upprepar sig efter supercykeln

$$
L=\mathrm{lcm}(P_1,\ldots,P_n).
$$

Därför räcker ett enda $L$-fönster för att beskriva hela den periodiska framtiden.

## Peak lockout

Definiera

$$
M=\max_t O(t).
$$

Om det finns $K$ objekt totalt och minst $X$ måste vara fria vid varje tidpunkt krävs

$$
K-O(t)\ge X
$$

för alla $t$.

Detta är ekvivalent med

$$
M\le K-X,
$$

eller

$$
K\ge X+M.
$$

När $M$ är känt är detta det exakta statiska kapacitetsvillkoret.

## Densitetsgolvet

Varje system är aktivt under andelen

$$
\frac{d_i}{P_i}
$$

av tiden. Den genomsnittliga samtidiga beläggningen är därför

$$
\rho=\sum_i\frac{d_i}{P_i}.
$$

Eftersom maximum inte kan ligga under medelvärdet och $M$ är heltal gäller

$$
M\ge\lceil\rho\rceil.
$$

Därmed följer det billigare nödvändiga villkoret

$$
K\ge X+\lceil\rho\rceil.
$$

Densiteten ger ett golv. Den säger inte hur de periodiska restmängderna faktiskt kan sammanfalla.

## Faser som beslut

Om systemen har fria faser $\varphi$ är den relevanta optimeringsstorheten

$$
M^*=\min_{\varphi}\max_t O_{\varphi}(t).
$$

En kapacitet $K-X$ räcker då om och endast om

$$
M^*\le K-X.
$$

Det skiljer ett färdigfasat schema från ett optimeringsproblem över faser.

## Rörlig kapacitet och fasta resurser är olika problem

Om varje ankomst får använda vilken ledig resurs som helst är peak lockout $M$ den relevanta storheten.

Om varje periodiskt system däremot måste återanvända samma fasta resurs vid varje återkomst uppstår ett färgningsproblem.

Bygg konfliktgrafen $G$:

- en nod per periodiskt system,
- en kant mellan två noder om systemen någon gång kan vara aktiva samtidigt.

Det minsta antalet fasta resurser är då <a name="cite-1"></a>[[1]](#ref-1)

$$
\chi(G),
$$

grafens kromatiska tal.

Dessa två storheter behöver inte vara lika.

## Triangelexemplet

Ta tre system med period $6$:

$$
A=\{0,1,2,3\},
$$

$$
B=\{2,3,4,5\},
$$

$$
C=\{4,5,0,1\}.
$$

Varje par överlappar, så konfliktgrafen är en triangel:

$$
\chi(G)=3.
$$

Men vid varje rest modulo $6$ är exakt två system aktiva:

$$
M=2.
$$

Alltså kan rörlig kapacitet kräva två resurser samtidigt som fasta resursidentiteter kräver tre.

## Varför densiteten inte räcker

Två instanser kan ha samma $\rho$ och ändå olika $M$ därför att perioder och aktiva rester passar ihop olika.

Det är här gcd- och CRT-strukturen blir nödvändig.

Tågrälssatsen I anger kapacitetsvillkoret. Tågrälssatsen II avgör vilka system som faktiskt kan vara samtidiga. Tågrälssatsen III beskriver och räknar deras vittnesklasser.

## Referenser och proveniens

<a name="ref-1"></a>**[1]** D. B. West, *Introduction to Graph Theory*, 2nd ed., Prentice Hall, 2001. Konfliktgrafer och kromatiskt tal. [↩](#cite-1)

**[2]** Historiskt original: https://www.flashback.org/sp95456759

**[3]** Prior-art-kommentar till originalet: https://www.flashback.org/sp95742623

**[4]** Operationalisering av perioder/rester: https://github.com/GeGGe01/chrono-pi

---

**Föregående:** [Kalenderkrockssatsen]([sv]-Kalenderkrockssatsen) · **Nästa:** [Tågrälssatsen II]([sv]-Tågrälssatsen-II)
