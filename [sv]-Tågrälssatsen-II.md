# Tågrälssatsen II — simultanitet

Tågrälssatsen II karakteriserar exakt när en vald mängd periodiska system kan vara aktiva samtidigt.

Konfliktgrafer är användbara, men de ser bara parvisa konflikter. De minns inte vilka rester som gjorde konflikterna möjliga. För verklig simultanitet behövs den fulla restinformationen.

## Aktiva restmängder

Låt system $i$ ha period $P_i$ och aktiv restmängd

$$
A_i\subseteq\mathbb Z/P_i.
$$

För ett periodiskt tåg med fas $\varphi_i$ och uppehåll $d_i$ består $A_i$ av de rester där tåget befinner sig inne på stationen.

Välj en mängd system $J$.

## Satsen

Systemen i $J$ kan vara aktiva samtidigt om och endast om det går att välja en rest

$$
a_i\in A_i
$$

för varje $i\in J$ så att

$$
a_i\equiv a_j
\pmod{\gcd(P_i,P_j)}
$$

för alla $i,j\in J$.

När en sådan resttupel finns ger den generaliserade kinesiska restsatsen ett gemensamt heltal $t$ <a name="cite-1"></a>[[1]](#ref-1) som uppfyller

$$
t\equiv a_i\pmod{P_i}
$$

för alla $i\in J$.

Omvänt, om en gemensam tidpunkt $t$ redan finns, väljer man helt enkelt

$$
a_i=t\bmod P_i,
$$

och samtliga gcd-villkor följer automatiskt.

## Kvantifikatorn är hela poängen

Villkoret är

$$
\exists\ \text{en tupel som fungerar för alla par}.
$$

Det är inte

$$
\forall\ \text{par finns någon egen tupel}.
$$

Det senare räcker bara för parvisa konflikter.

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

Varje par överlappar, så konfliktgrafen är en triangel.

Men eftersom

$$
\gcd(6,6)=6
$$

måste en verklig trippelkrock använda samma rest modulo $6$.

Här är

$$
A\cap B\cap C=\varnothing.
$$

Alltså finns ingen trippelkrock.

Konfliktgrafen minns att varje par kan mötas. Tågrälssatsen II minns vilken rest som måste bära hela samtidigheten.

## Restklasser och Helly-liknande struktur

När en specifik restklass har valts för varje modulus räcker parvis gcd-kompatibilitet för global kompatibilitet genom generaliserad CRT.

De större aktiva mängderna $A_i$ har däremot inte denna egenskap automatiskt. Där måste man först hitta en och samma globalt koherent resttupel.

Det är därför en pargraf både kan överdriva och missa simultanitetsstruktur.

## Kopplingen till Kalenderkrockssatsen

För två kalendrar med perioder $P,Q$ och målrestmängder $S,T$ blir satsen

$$
\exists a\in S,\ b\in T:
\quad
a\equiv b
\pmod{\gcd(P,Q)}.
$$

Det är exakt Kalenderkrockssatsen.

Tågrälssatsen II är alltså multisytems-versionen av samma kongruensproblem.

## Från II till III

Tågrälssatsen II svarar på om en vald mängd system kan ha ett gemensamt vittne.

Nästa fråga är hur många olika vittnesklasser som finns i en supercykel.

Det är Tågrälssatsen III.


## Referenser och proveniens

<a name="ref-1"></a>**[1]** T. M. Apostol, *Introduction to Analytic Number Theory*, Springer, 1976. Generaliserad CRT och kongruenskompatibilitet. [↩](#cite-1)

**[2]** Historiskt original: https://www.flashback.org/sp95735269

**[3]** Relevant implementation: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/residue/crt.ts

---

**Föregående:** [Tågrälssatsen I]([sv]-Tågrälssatsen-I) · **Nästa:** [Tågrälssatsen III]([sv]-Tågrälssatsen-III)
