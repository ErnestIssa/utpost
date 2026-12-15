# Teknisk motivering: Prestanda

## Beslut
Jobbet **Prestanda** är ett obligatoriskt krav i branch protection på `main` och får stoppa en merge när överförd totalvikt överstiger 85 kB, JavaScript överstiger 66 kB eller layoutskift (CLS) överstiger 0,1 på startsidan, en guide eller en tur – medan laddtid (LCP över 2,5 s) bara ger en varning.

## Vad den stoppar och vad den släpper igenom
Jobbet startar hela appen via `docker compose up -d --build --wait` (samma nginx- och API-image som i staging), kör Lighthouse via `npm run perf -- --runs 3` mot tre sidor (`/`, `/guider/<första guiden>` och `/turer/1`) som simulerad mobil på långsamt 4G, och kör `npx @lhci/cli@0.16.1 assert` mot `lighthouserc.json`. Det stoppar konkreta vikt- och layoutregressioner – till exempel om `gzip` i nginx råkar slås av, om ett tungt npm-paket läggs in eller om bilder läggs in utan `width`/`height` (vår naiva bildversion gav CLS 0,23 och 1 099 kB bilder). I vårt eget repo stoppade kontrollen PR #99 (`m10-matning`) direkt när startgränsen låg på `150000` byte för `resource-summary:script:size`: den okomprimerade JS-bundlen vägde `150103` byte i alla nio mätningar (`150103, 150103, 150103` på alla tre sidorna), alltså 103 byte över taket. Efter optimeringarna i PR #100–#104 sänktes budgeten till 85 000 byte totalvikt och 66 000 byte JavaScript (ca 6–10 % marginal över guidesidan som är tyngst med 77 074 byte totalt och 62 350 byte JS).

Röd körning: https://github.com/utpost-team/utpost/actions/runs/46844636759/job/143333671506

Kontrollen ser däremot inte inloggade sidor (som `/profil`), inte interaktionsprestanda efter sidladdning (t.ex. filtrering i `TourSearchFilter`) och inte API-långsamhet vid stora datamängder eftersom den bara mäter tre publika sidor mot en liten seedad databas. Den stoppar inte heller om LCP passerar 2,5 s eftersom `largest-contentful-paint` är satt till `warn`.

## Alternativet vi valde bort
Ett realistiskt alternativ någon i teamet hade kunnat välja var en ren statisk bundlestorlekskontroll i `Build`-jobbet (t.ex. `size-limit` på `client/dist`) kombinerad med manuella Lighthouse-körningar vid behov. Det hade gått på några sekunder utan Docker och utan extra jobb i pipelinen. Vi valde bort det eftersom en statisk kontroll på disk bara mäter byggda filer: den hade inte upptäckt att nginx saknade `gzip` för `application/graphql-response+json` (PR #102), inte hur stort startsidans GraphQL-svar var över nätet (PR #103) och aldrig fångat layoutskift från bilder utan mått (PR #104).

## Priset
- **Väntetid:** Jobbet tar knappt 3 minuter (t.ex. 2 min 49 s i körning `48070651406`: ca 35 s för Docker Compose och ca 2 min för 9 Lighthouse-körningar). Eftersom `Prestanda` är required i rulesetet på `main` är det i dag det långsammaste blockerande jobbet på varje PR, även på rena dokumentations- eller backendändringar.
- **Resurser/pengar:** 0 kr i direkta pengar på GitHubs fria nivå, men varje PR-push och merge förbrukar ca 3 Actions-minuter och bygger samma Docker-images ytterligare en gång utöver `Säkerhet` och `Image`.
- **Falsklarm:** Låga på själva assertions eftersom överförda byte är identiska mellan körningar och LCP bara varnar, men tillfälliga fel i containerstart eller `npx`-hämtning kan förekomma.
- **Underhåll:** Snäva marginaler (6 % på JS, 10 % på totalvikt) gör att nya funktioner med större beroenden eller bilder kräver antingen optimering eller en medveten justering i `lighthouserc.json`, och `scripts/perf.mjs` måste hållas synkad med appens routes och GraphQL-fråga.

## Vad som hade fått mig att byta
- Om väntetiden passerar ca 5 minuter (t.ex. när fler sidor läggs till) utan att vi delar byggda images mellan jobben – då hade jag bytt till en snabb statisk bundle-check som blockerande PR-krav och kört full Lighthouse nattligen eller efter deploy mot staging.
- Om den smala 6 %-marginalen leder till att teamet rutinmässigt höjer gränserna i `lighthouserc.json` utan diskussion i stället för att optimera – då ger spärren falsk trygghet och bör ersättas av sidvisa gränser (`assertMatrix`) eller riktiga användarmätningar (RUM).

## Dokumentationen jag läste
Sidan: https://github.com/GoogleChrome/lighthouse-ci/blob/main/docs/configuration.md#assert
Läst: 2026-12-11
Det som avgjorde: Sidan dokumenterar de tre nivåerna `off`, `warn` (skriver till stderr men avslutar med kod 0) och `error` (avslutar med felkod ≠ 0), samt att resursbudgetar kan skrivas direkt som `resource-summary:<resourceType>:(size|count)` med `maxNumericValue` i byte i stället för kilobyte som i en separat `budget.json`. Det avgjorde att vi samlade reglerna i `lighthouserc.json`, lät deterministiska vikt- och CLS-gränser vara `error` och satte `largest-contentful-paint` som `warn`.
Det den inte svarade på: Vilka konkreta byte-gränser och marginaler som passar vår egen app (det krävde egna före-/eftermätningar med `npm run perf`) och hur mycket `largest-contentful-paint` faktiskt varierar på GitHub Actions `ubuntu-latest`-runners; den varnar inte heller tydligt för att standardvärdet `aggregationMethod: "optimistic"` kan släppa igenom enstaka sämre delkörningar om man inte uttryckligen sätter `median` eller `pessimistic`.

## Underskrift
Joakim, 2026-12-11

Jag har skrivit det här själv och kan försvara det muntligt.
