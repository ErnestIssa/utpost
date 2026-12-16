# Teknisk motivering: Spärren före deploy (`needs` på Image och Deploy)

## Beslut
`Image` får hoppas över (och därmed aldrig publicera en image) när `Quality`, `Build` eller `Integration` är röda – även om någon skulle vilja “bara bygga imagen ändå”.

## Vad den stoppar och vad den släpper igenom
Spärren sitter i `needs:` på jobben `Image` och `Deploy → Azure staging` i `.github/workflows/ci.yml`. `Image` kräver `[quality, build, integration]`. `Deploy` kräver `[image, integration]`. Om något av de jobben faller körs inte nästa steg i kedjan – det blir *skipped*, inte grönt.

Röd körning: https://github.com/utpost-team/utpost/actions/runs/40525111178

Där (PR #73, kedjetestet där ett GraphQL-fält togs bort ur schemat) blev både `Quality` (typecheck) och `Integration` (`test:api`) röda. `Image` hoppades över helt. Det är precis vad spärren ska göra: ingen image av kod som redan faller i lint/typ/tester eller mot riktiga databaser.

Det den *inte* ser via `needs` är `Säkerhet` och `Prestanda`. De krävs för merge via rulesetet på `main`, men de står inte i `Image`s `needs`. På PR #99 var både `Prestanda` och `Säkerhet` röda medan `Image` ändå körde klart: https://github.com/utpost-team/utpost/actions/runs/46844636759. Merge blockeras alltså där – men imagen byggs ändå på PR:en.

## Alternativet vi valde bort
Att lägga även `Säkerhet` och `Prestanda` i `needs` på `Image`. Det hade varit rimligt om vi ville att dockerbygget aldrig startar förrän skanning och Lighthouse är gröna. Vi valde bort det för att de jobben tar ungefär 1,5–2,5 minuter och redan kör parallellt; Image väntar redan på Integration. Rulesetet stoppar merge ändå. Att duplicera samma spärr i `needs` hade mest gjort PR-feedback långsammare utan att ge mer skydd mot en merge.

## Priset
På varje PR där Quality/Build/Integration är gröna väntar Image på Integration (ofta ~40–50 s bara för databaserna) innan dockerbygget börjar. När något av dem är rött sparar vi tvärtom runner-tid: Image hoppas över och vi slipper bygga två images i onödan. Priset är alltså lite längre kedja när allt är grönt, plus att man måste förstå skillnaden mellan `needs` (hoppar över jobb) och required checks (blockerar merge).

## Vad som hade fått mig att byta
Om vi började publicera preview-images från PR:ar till staging, eller om en sårbarhet som bara `Säkerhet` fångar faktiskt hade hamnat i GHCR trots röd skanning. Då hade jag velat ha `security` (och eventuellt `performance`) i `needs` innan något pushas till registret – inte bara som required check på merge.

## Dokumentationen jag läste
Sidan: https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idneeds
Läst: 2026-12-16
Det som avgjorde: sidan säger uttryckligen att om ett jobb i `needs` failar eller skippas, skippas alla jobb som beror på det (om man inte sätter `if: always()`). Det är därför vår `Image` blir *skipped* och inte “försöker ändå” när Integration är röd.
Det den inte svarade på: hur `needs` förhåller sig till required status checks i ett ruleset – alltså att ett jobb kan vara required för merge utan att ligga i `needs`, vilket är precis hur vi kör `Säkerhet` och `Prestanda`.

## Underskrift
Ernest Issa, 2026-12-16

Jag har skrivit det här själv och kan försvara det muntligt.
