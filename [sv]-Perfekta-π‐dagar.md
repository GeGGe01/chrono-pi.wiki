# Perfekta π-dagar

En perfekt π-dag är inte en egenskap som ett datum har av naturen. Den uppstår först när vi har bestämt hur ett dygn ska läsas.

Samma dygn kan exempelvis heta olika saker i den gregorianska, julianska och islamiska kalendern. Skriver man sedan år, månad och dag i en bestämd ordning får man en sifferföljd. Ibland råkar den följden börja som decimalutvecklingen av π:

$$
\pi = 3.141592653589793\ldots
$$

Det är hela utgångspunkten för chrono-pi: inte att π gömmer sig i kalendern, utan att undersöka exakt när en i förväg fastställd kalenderläsning råkar producera dess siffror.

## Definition

Låt $j$ vara ett dygn på den linjära Julian Day Number-axeln (JDN). En kalenderläsare $C$ ger datumfält för dygnet:

$$
C(j) = (\text{år}, \text{månad}, \text{dag}).
$$

En läsregel $R$ anger vilka fält som används, i vilken ordning och med vilken bredd. Exempelvis kan en regel läsa `yy-m-dd`, medan en annan läser `mm-dd-yy`.

Ett dygn är en π-träff enligt $(C,R)$ när den sifferföljd som regeln producerar överensstämmer med den valda π-instansen till den angivna längden.

En perfekt π-dag är alltså alltid relativ till:

- kalendern,
- datumordningen och fältbredderna,
- den tillåtna konverteringen från JDN,
- och hur många π-siffror som krävs.

Detta är inte en svaghet i definitionen. Det är själva poängen. Om reglerna inte skrivs ut före sökningen kan man alltid ändra dem efteråt tills ett önskat datum passar. Då har man inte hittat något; man har bara formatterat fram det.

## JDN är axeln, kalendrarna är läsningarna

JDN är det gemensamma dygnet. Kalendern är namnet som ges åt dygnet.

Det innebär att en juliansk träff och en gregoriansk träff kan avse exakt samma JDN, trots att år, månad och dag skiljer sig. Därför är det missvisande att säga att ett datum “konverteras från gregorianskt”. Det korrekta är att samma dygn läses genom två olika kalenderfunktioner.

Den gregorianska kalendern är ofta den mest begripliga visningsankaren för en svensk läsare, men den är inte den matematiska sanningen. JDN är den linjära sanningen; kalendrarna är olika koordinatsystem ovanpå den.

## Vad som faktiskt undersöks

För varje tillåten kombination av kalender och läsregel letar chrono-pi efter dygn som ger rätt sifferföljd. Systemet behandlar inte framtiden som en rad datum som måste läsas ett i taget. När kalenderläsningen är periodisk kan dess träffar beskrivas som rester modulo en period.

Det gör den öppna frågan ändlig på rätt nivå:

> Vilka restklasser innehåller π-träffar?

Därifrån kan konkreta datum räknas fram. När flera kalendrar jämförs blir det ett problem om vilka restklasser som kan sammanfalla — ämnet för Kalenderkrockssatsen i nästa sida.

## Vad detta inte påstår

En π-träff visar inte att ett visst datum är kosmiskt utvalt. Den visar att en tydligt deklarerad numerisk läsning av en kalender ger en bestämd följd siffror.

Det är tillräckligt intressant. Dels därför att reglerna kan verifieras oberoende, dels därför att samma regelverk kan studeras matematiskt: med periodicitet, kongruenser, kinesiska restsatsen och separata vittneskontroller.

## Proveniens

Den första publika formuleringen av idén finns i Flashback-inlägget [[Den ultimata π-dagen — Introduktion](https://www.flashback.org/sp95150062)](https://www.flashback.org/sp95150062). Denna sida är den aktuella, korrigerade definitionen; äldre beräkningar återges inte automatiskt som del av den.

Implementation och läsregler ska alltid läsas mot den commit som sidan hänvisar till. Den här versionen utgår från [[chrono-pi commit ](https://github.com/GeGGe01/chrono-pi/tree/1f77a11c6603dfbb2f4e05f1721a95767732e97b)`[1f77a11c6603dfbb2f4e05f1721a95767732e97b](https://github.com/GeGGe01/chrono-pi/tree/1f77a11c6603dfbb2f4e05f1721a95767732e97b)`](https://github.com/GeGGe01/chrono-pi/tree/1f77a11c6603dfbb2f4e05f1721a95767732e97b).