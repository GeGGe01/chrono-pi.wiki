# Perfekta π-dagar — introduktion

Chrono-pi börjar med ett enkelt men lätt missförstått objekt: **ett absolut dygn som, under en i förväg fastställd kalenderläsning, ger en sifferföljd som matchar π**.

Det är inte ett påstående om att ett datum “är” π. Det är ett påstående om en specificerad representation.

## Absolut dygn och kalenderläsning

Låt $j$ vara ett dygn på Julian Day Number-axeln, JDN.

En kalenderläsare $C$ ger datumfält:

$$
C(j)=(\text{år},\text{månad},\text{dag}).
$$

En läsregel $R$ anger vilka fält som används, i vilken ordning och med vilken bredd.

Ett dygn är en π-träff enligt $(C,R)$ när den resulterande sifferföljden överensstämmer med den valda prefixföljden av π.

## Definition — perfekt π-dag

En **perfekt π-dag** är ett absolut dygn $j$ som är en π-träff enligt en uttryckligen angiven kombination av:

- kalender,
- datumordning,
- fältbredder,
- tillåten kalenderkonvertering,
- antal π-siffror som ska matchas.

Reglerna ska vara deklarerade före sökningen. Annars kan man formattera fram det resultat man vill ha.

## JDN är sanningsaxeln

Samma JDN kan ha olika datumetiketter i olika kalendrar.

Det innebär att två kalenderträffar kan vara olika som text men identiska som absolut dygn. Chrono-pi behandlar därför kalendern som en läsning ovanpå JDN, inte som själva tidsaxeln. <a name="cite-1"></a>[[1]](#ref-1)

## Från datum till periodicitet

När en kalenderläsning är periodisk behöver framtiden inte skannas dygn för dygn.

För en given kalender och läsregel kan träffarna beskrivas som aktiva restklasser modulo en period:

$$
A\subseteq\mathbb Z/P.
$$

Den egentliga frågan blir då:

> Vilka restklasser innehåller träffar, och när kan flera sådana restklasser motsvara samma absoluta dygn?

Den andra frågan är Kalenderkrockssatsen.

## En träff är inte en rangordning

Singel-, dubbel- och trippelträffar är egenskaper hos ett absolut dygn under ett givet regelverk.

De är inte värdeomdömen. Ett dygn får fler samtidiga läsningar, inte högre matematisk status.

## Referenser och proveniens

<a name="ref-1"></a>**[1]** E. M. Reingold & N. Dershowitz, *Calendrical Calculations: The Ultimate Edition*, Cambridge University Press, 2018. [↩](#cite-1)

**[2]** Historiskt original: https://www.flashback.org/sp95150062

**[3]** Implementation och läsregler: https://github.com/GeGGe01/chrono-pi

---

**Nästa:** [Kalenderkrockssatsen]([sv]-Kalenderkrockssatsen)
