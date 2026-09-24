# Tågrälssatsen III — vittnesrummet

Tågrälssatsen III identifierar det ändliga objekt som ligger bakom en periodisk simultanitetsfråga.

I stället för att skanna en hel supercykel räknar man de koherenta resttupeler som faktiskt kan motsvara gemensamma tidpunkter.

![Vittnesrummet — från aktiva rester via gcd-kompatibilitet och CRT till vittnesklasser](https://raw.githubusercontent.com/GeGGe01/chrono-pi/wiki-canonical/wiki/assets/witness-space.svg)

## Två mängder

Välj en mängd periodiska system $J$ med perioder $P_i$ och aktiva restmängder $A_i$.

Sätt

$$
L_J=\mathrm{lcm}(P_i:i\in J).
$$

Låt $C_J$ vara mängden koherenta aktiva resttupeler:

$$
C_J=\{(a_i): a_i\in A_i,\ a_i\equiv a_j\pmod{\gcd(P_i,P_j)}\text{ för alla }i,j\}.
$$

Låt $W_J$ vara de faktiska gemensamma vittnena modulo supercykeln:

$$
W_J=\{t\in\mathbb Z/L_J: t\bmod P_i\in A_i\text{ för alla }i\in J\}.
$$

## Satsen

Avbildningen

$$
t\longmapsto (t\bmod P_i)_{i\in J}
$$

är en bijektion

$$
W_J\leftrightarrow C_J.
$$

### Injektivitet

Om två tidpunkter $t,t'$ ger samma rest modulo varje $P_i$, delar varje $P_i$ skillnaden $t-t'$.

Därmed delar även

$$
L_J=\mathrm{lcm}(P_i)
$$

skillnaden.

Alltså är $t$ och $t'$ samma punkt modulo $L_J$.

### Surjektivitet

Varje tupel i $C_J$ uppfyller de parvisa gcd-villkoren.

Generaliserad CRT ger därför exakt en lösningsklass modulo $L_J$. <a name="cite-1"></a>[[1]](#ref-1)

## Antalet vittnen

Sätt

$$
N_J=|C_J|=|W_J|.
$$

Då gäller:

- $N_J=0$: ingen gemensam samtidighet finns,
- $N_J>0$: det finns exakt $N_J$ vittnesklasser per supercykel.

Varje vittnesklass fortsätter som

$$
t=t_0+mL_J,\qquad m\in\mathbb Z.
$$

Medelintervallet mellan alla vittnen är

$$
L_J/N_J,
$$

men detta ska inte förväxlas med en ny period.

## Sökrymden

En naiv algoritm kan kontrollera varje tidpunkt i

$$
0,\ldots,L_J-1.
$$

Men $L_J$ kan vara astronomiskt.

Satsen visar att den relevanta strukturen i stället är de aktiva restmängderna och deras kompatibilitet.

Man kan representera problemet med en nod $(i,a)$ för varje aktiv rest $a\in A_i$, och låta kompatibilitet mellan olika system avgöras av gcd-villkoret.

En global samtidig krock motsvarar då ett val av exakt en rest från varje berört system som är ömsesidigt kompatibelt.

Hårdheten försvinner inte.

Den flyttar från tidsaxeln till kompatibilitetsrummet.

## Trippel-π som kontrollfall

I den specificerade modellen används perioderna

$$
146\,097,
\quad
106\,310,
\quad
1\,205\,300
$$

dygn för gregoriansk, tabulär Hijri respektive cyklisk 33-årig persisk modell.

Här gäller

$$
\gcd(146097,106310)=1,
$$

$$
\gcd(146097,1205300)=1,
$$

men

$$
\gcd(106310,1205300)=10.
$$

Hijri- och Persien-resterna måste därför dessutom vara kompatibla modulo $10$.

I den specificerade konventionen överlever nio sådana Hijri–Persien-par. Den gregorianska modellen bidrar fyra kompatibla rester, vilket ger

$$
N=4\cdot 9=36
$$

trippelvittnesklasser per supercykel.

Supercykeln är

$$
L=
1\,872\,020\,381\,597\,100
$$

dygn.

Den exakta räkningen $36$ är modell- och konventionsberoende. Gcd-filtret är den strukturella delen.

## Relation till Tågrälssatsen I och II

Tågrälssatsen II avgör vilka systemmängder som kan ha ett gemensamt vittne.

Tågrälssatsen III räknar deras vittnesklasser.

Tågrälssatsen I kan sedan ta maximumet över den samtidighet som faktiskt existerar.

Det ger kedjan

$$
\text{kompatibilitet}
\rightarrow
\text{vittnesrum}
\rightarrow
\text{peak lockout}.
$$


## Referenser och proveniens

<a name="ref-1"></a>**[1]** T. M. Apostol, *Introduction to Analytic Number Theory*, Springer, 1976. Kongruenser och CRT-bijectionen. [↩](#cite-1)

**[2]** Historiskt original: https://www.flashback.org/sp95742595

**[3]** Vittnesenumerering: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/residue/witness.ts

**[4]** Oberoende verifiering: https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/residue/verify.ts

---

**Föregående:** [Tågrälssatsen II]([sv]-Tågrälssatsen-II) · **Nästa:** [The Flashback Theorem]([sv]-The-Flashback-Theorem)
