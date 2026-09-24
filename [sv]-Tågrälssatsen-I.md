# Tågrälssatsen I — kapacitet och peak lockout

Tågrälssatsen I behandlar den enklaste frågan i ett periodiskt resursproblem:

**Hur stor samtidig belastning kan systemen skapa, och vilken kapacitet krävs för att alltid ha tillräckligt många fria resurser?**

Det är ett statiskt kapacitetsproblem. Simultanitetens exakta struktur utvecklas vidare i Tågrälssatsen II och III.

## Periodiska aktiva mängder

Låt system (i) ha period (P_i).

Under vissa rester modulo (P_i) är systemet aktivt eller blockerande. Låt

[
B_i \subseteq \mathbb Z/P_i
]

vara denna mängd och

[
d_i = |B_i|.
]

Definiera indikatorn

[
\chi_i(t)=
\begin{cases}
1, & t \bmod P_i \in B_i,\\
0, & \text{annars.}
\end{cases}
]

Den samtidiga beläggningen är

[
O(t)=\sum_i \chi_i(t).
]

Alla system tillsammans upprepar sig efter supercykeln

[
L=\mathrm{lcm}(P_1,\ldots,P_n).
]

Därför räcker ett enda (L)-fönster för att beskriva hela den periodiska framtiden.

## Peak lockout

Definiera

[
M=\max_t O(t).
]

(M) är den största samtidiga beläggningen, eller i lockout-tolkningen det största antalet blockerade objekt samtidigt.

Om det finns (K) objekt totalt och minst (X) måste vara fria vid varje tidpunkt krävs

[
K-O(t)\ge X
]

för alla (t). Detta är ekvivalent med

[
M\le K-X,
]

eller

[
K\ge X+M.
]

Detta är det exakta statiska kapacitetsvillkoret när (M) är känt.

## Densitetsgolvet

Varje system är aktivt under andelen

[
\frac{d_i}{P_i}
]

av tiden. Den genomsnittliga samtidiga beläggningen är därför

[
\rho=\sum_i \frac{d_i}{P_i}.
]

Eftersom (M) är ett heltal och inte kan ligga under medelvärdet gäller

[
M\ge \lceil \rho \rceil.
]

Därmed följer det billiga nödvändiga kapacitetsvillkoret

[
K\ge X+\lceil \rho \rceil.
]

Detta är ett golv, inte en fullständig lösning. Densiteten mäter hur mycket aktivitet som finns totalt, men inte hur perioderna kan låsa mot varandra.

## Faser som beslut

Om systemen har fria faser (
arphi) är den relevanta optimeringsstorheten

[
M^*=\min_{\varphi}\max_t O_{\varphi}(t).
]

Då är frågan om en given kapacitet (K-X) räcker:

[
M^*\le K-X.
]

Det skiljer ett färdigfasat schema från ett verkligt optimeringsproblem. I det första fallet mäts toppen. I det andra väljs faserna för att minimera toppen.

## Rörlig kapacitet och fasta resurser är olika problem

Om varje ankomst får använda vilken ledig resurs som helst räcker maximal samtidig beläggning:

[
M=\max_t O(t).
]

Om varje periodiskt system däremot måste återanvända samma fasta resurs vid varje återkomst uppstår ett färgningsproblem.

Bygg konfliktgrafen (G):

- en nod per periodiskt system,
- en kant mellan två noder om systemen någon gång kan vara aktiva samtidigt.

Det minsta antalet fasta resurser är då

[
\chi(G),
]

grafens kromatiska tal.

Dessa två storheter behöver inte vara lika.

## Ett litet motexempel

Ta tre system med period (6):

[
A=\{0,1,2,3\},
]

[
B=\{2,3,4,5\},
]

[
C=\{4,5,0,1\}.
]

Varje par överlappar, så konfliktgrafen är en triangel och kräver tre färger:

[
\chi(G)=3.
]

Men vid varje rest modulo (6) är exakt två system aktiva. Därför är

[
M=2.
]

Alltså:

[
M=2
\qquad\text{men}\qquad
\chi(G)=3.
]

Det visar varför "hur många resurser behövs?" måste specificeras. Rörlig kapacitet och fasta återanvändningsregler är inte samma problem.

## Varför densiteten inte räcker

Densiteten kan vara ett bra golv, men den ser inte restgeometrin.

Två instanser kan ha samma (
ho) och ändå helt olika peak lockout därför att deras perioder och aktiva rester passar ihop på olika sätt.

Det är här gcd- och CRT-strukturen blir nödvändig.

Tågrälssatsen I säger hur peak lockout och kapacitet hänger ihop.

Tågrälssatsen II beskriver exakt när en vald mängd periodiska system kan vara aktiva samtidigt.

Tågrälssatsen III identifierar de koherenta resttupelerna med de faktiska vittnesklasserna modulo supercykeln.

Därmed får (M) ett tydligt jobb: det är maximumet över den simultanitet som faktiskt kan existera.

## Sammanfattning

För periodiska aktiva mängder gäller

[
O(t)=\sum_i \chi_i(t),
]

[
M=\max_t O(t),
]

[
\rho=\sum_i \frac{d_i}{P_i},
]

och

[
M\ge\lceil\rho\rceil.
]

Om (K) objekt finns och minst (X) måste vara fria:

[
K\ge X+M.
]

Densitetsversionen

[
K\ge X+\lceil\rho\rceil
]

är ett billigt nödvändigt förfilter.

Den exakta toppen kräver information om hur de periodiska restmängderna faktiskt kan sammanfalla. Det är nästa steg i Tågrälssatsen.
