# The Flashback Theorem IV — samma framtid, inte samma fasad

Den formella satsen säger att en oändlig fulltaktskörning i ett ändligt framtidsrelevant tillståndsrum motsvarar en nåbar fulltaktscykel.

Den praktiska frågan är svårare:

**När är två tillstånd faktiskt samma?**

Detta är den operationella sidan av Tibiasatsen / The Flashback Theorem.

Någon separat publicerad Del III ingår inte i den historiska Flashback-serien. Denna sida följer därför den publicerade Del IV, men skriver resonemanget i kanonisk form.

## Framtidsekvivalens

Två lägen får återanvända samma lösning först när de ger samma framtida problem.

Det räcker inte med samma datum eller samma synliga fas.

Ett framtidsrelevant tillstånd måste fånga

- samma regler,
- samma kvarvarande resurser,
- samma cooldowns,
- samma tillåtna nästa steg,
- samma semantik för hur tillståndet utvecklas.

Det är detta som menas med en flashback:

$$
\text{samma framtidsrelevanta tillstånd}
\Rightarrow
\text{samma framtida problem}.
$$

Historien som ledde dit är irrelevant om den inte längre kan påverka framtiden.

## Frö är inte minne

Det är lätt att blanda ihop historiska indata med endogent minne.

Ett frö väljer en körning.

Ett minne förändrar vad som får hända i nästa körning.

I chrono-pis Reckoning-lager används exempelvis mergefakta för att deterministiskt välja ett sökfönster. Samma mergebeskrivning ger samma sökning.

Men resultatet från merge $n$ förändrar inte automatiskt vilka val som är möjliga i merge $n+1$.

Det betyder att mergehistoriken där fungerar som parameterisering, inte som dynamiskt spelstate.

För att ett verkligt $z$ ska finnas måste tidigare utfall begränsa framtida övergångar.

Cooldowns, förbrukade resurser eller en kvarvarande frontier är exempel på sådant minne.

## Falska flashbacks

Om ett framtidsrelevant fält utelämnas kan två lägen felaktigt kollapsa till samma state trots att deras framtider skiljer sig.

Det är en **falsk flashback**.

Motsatt fel är också möjligt.

Om irrelevant historik sparas för alltid kan tillståndet bli så detaljerat att två framtidsmässigt identiska lägen aldrig identifieras som samma.

Den praktiska regeln är därför:

> Bevara all och endast framtidsrelevant information.

## Samma state under samma semantik

Ett internt state räcker inte ensamt.

Låt $\sigma$ beteckna sökningens semantik: kalenderdefinitioner, konventioner, regelversioner och andra regler som avgör vilka framtida övergångar som är giltiga.

Då bör återanvändning förstås som en egenskap hos

$$
(s,\sigma),
$$

inte bara $s$.

Ändras $\sigma$ är en gammal lösning inte automatiskt giltig för den nya framtiden.

Detta ger en operationell regel:

> Flashback är tillåten endast mellan framtidsekvivalenta tillstånd under samma semantik.

## Append-only som korrekthetsmekanism

Ett append-only-regelverk är därför mer än presentation.

Om en ny kalender, datumordning eller regel läggs till ändras mängden möjliga framtider.

Gamla resultat kan fortfarande vara historiskt giltiga under sin gamla regelversion, men den nya sökrymden måste bedömas under den nya semantiken.

Versioneringen gör godtycket explicit i stället för att låta regler förändras retroaktivt.

## JDN som sanningsaxel

I kalenderdelen är JDN den absoluta axeln.

Kalendernamn är olika läsningar av samma absoluta dygn.

Ett gregorianskt datum kan fungera som presentationsankare, men ankaret är inte själva sanningen.

Det absoluta dygnet är det gemensamma objektet.

Detta är viktigt när olika kalendrar ger olika datumetiketter åt samma vittne.

## Statisk flashback i kalenderkärnan

Den deterministiska CRT-kärnan innehåller en enkel statisk variant av principen.

När olika sökvägar reducerar till samma kanoniska kongruensklass

$$
t\equiv r\pmod L,
$$

behöver fortsättningen från den klassen bara behandlas en gång.

Olika historier har reducerats till samma framtidsrelevanta matematiska läge.

Detta är inte den fulla dynamiska satsen, eftersom vittnen inte förbrukas och kalenderkärnan inte skapar endogent minne.

Men det är samma reduktionsprincip i sin enklaste form.

## Reckoning som kontrollfall

Reckoning använder mergefakta som deterministiskt frö för en begränsad sökning.

SHA, tid, additions, deletions, commitantal och andra versionsstyrda regler påverkar vilket sökfönster som körs.

Detta gör spelet reproducerbart men inte i sig till ett dynamiskt finite-state-system mellan merges.

Satsen ska därför inte pressas in där den inte behövs.

Det är en viktig del av operationaliseringen: modellen ska kunna säga både **här passar jag** och **här gör jag det inte**.

## Den korta versionen

Kalenderkrockssatsen kvoterar tid genom periodicitet.

Tågrälssatsen kvoterar simultanitet genom koherenta resttupeler.

The Flashback Theorem kvoterar historik genom framtidsekvivalens.

Gemensam princip:

> Hoppa inte över sökrymden. Lös bara inte samma framtid två gånger.

## Operationalisering

Kanonisk kodreferens för den statiska CRT-reduktionen:

https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/residue/crt.ts

Reckoning-kärnan:

https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/reckon/reckon.ts

Fortunes:

https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/packages/engine/src/reckon/fortunes.ts

JDN-ankare och kalenderns egen läsning:

https://github.com/GeGGe01/chrono-pi/blob/1f77a11c6603dfbb2f4e05f1721a95767732e97b/apps/site/src/lib/view.ts

Historiskt original: https://www.flashback.org/sp95794353
