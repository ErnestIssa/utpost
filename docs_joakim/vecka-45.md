# Vecka 45 – Serverless, FaaS och Serverless Framework

**Kursmål:** Cloud 2 (redogöra för Serverless Framework)

## Vad jag förstått

**Serverless Framework – vad det är och varför det blev stort:** I FaaS (Function-as-a-Service), som Azure Functions eller AWS Lambda, lämnar man inte in en hel container-image som i Container Apps utan bara en enskild funktion – plattformen äger processen, porten och skalningen per anrop. **Serverless Framework** är ett deklarativt CLI-verktyg som slog igenom stort (och gav hela området sitt namn) eftersom det samlade hela tjänsten i en enda `serverless.yml`-fil: `service` (tjänstens namn), `provider` (molnleverantör, runtime och region), `functions` (funktionerna och deras handlers) och `events` (den trigger som väcker varje funktion, t.ex. `httpApi: POST /resize`). När man kör `serverless deploy` paketerar verktyget koden, översätter YAML-filen till molnets egna infrastrukturresurser (på AWS via CloudFormation) och skapar funktioner, triggers och rättigheter i ett enda kommando – i stället för att manuellt klicka ihop API Gateway, IAM och Lambda.

**Läget i dag och vad man använder i stället:** I dag stöder Serverless Framework v4 bara AWS Lambda (och kräver kommersiell licens för större bolag över 2 MUSD i omsättning). Det gamla Azure-pluginet (`serverless-azure-functions`) byggde på v3, är arkiverat och underhålls inte längre, så ramverket går inte att använda för att deploya till Azure Functions. I stället väljer man i dag ofta antingen leverantörens egna verktyg (Azure Functions Core Tools + `az` CLI/Actions på Azure, AWS SAM på AWS eller `gcloud` på Google Cloud), ett molnoberoende IaC-verktyg som Terraform/Pulumi, eller en container-plattform. I Utpost valde vi Azures egna verktyg (Flex Consumption med `perInstanceConcurrency=1`, `skapa-funktion.sh` och GitHub Actions) för att lyfta ut CPU-tung bildomskalning ur API:ets enkeltrådade Node-loop så att `fetch`-väntan (I/O) inte längre blockerar andra endpoints som `/api/health`. Samtidigt håller vi själva bildlogiken portabel i ren JavaScript (`functions/src/image.js`) åtskild från Azure-specifika `process-image.js`, `host.json` och funktionsnyckeln (`authLevel: 'function'`, lagrad som secret hos API:et och aldrig i klienten).

## Var det syns i mitt arbete

**Cloud 2:** I teamrepots `docs/decisions/serverless.md` ([PR #87](https://github.com/utpost-team/utpost/pull/87)) under *Alternativ vi jämförde* finns stycket om **Serverless Framework** – vad `serverless.yml` och `sls deploy` gör, varför det valdes bort i Utpost (v4 stöder inte Azure och v3-pluginet är arkiverat) och när det i stället hade passat (ett AWS-projekt med flera Lambda-funktioner och triggers). Där finns också mätningarna före/efter som visar effekten av flytten (`GET /api/health` max sjönk från `983 ms` till `8 ms` under 10 samtidiga uppladdningar) samt kallstartsmätningen (`~1,4 s` kallstart mot `~0,2 s` varmt anrop).

**Funktionen och Deploy → Azure Functions på `main`:** Själva funktionen (`functions/src/process-image.js` med HTTP-triggern och portabla `functions/src/image.js`) lades in i [PR #82](https://github.com/utpost-team/utpost/pull/82), och i [PR #84](https://github.com/utpost-team/utpost/pull/84) sattes jobbet `Deploy → Azure Functions` upp i `.github/workflows/ci.yml`. På PR:en stod jobbet som *skipped*, och vid merge till `main` (commit `e06e874`, [körning 42811263765](https://github.com/utpost-team/utpost/actions/runs/42811263765/job/129813633982), 42 s) installerade det produktionsberoenden i `functions/`, loggade in i Azure via OIDC, deployade funktionen med `Azure/functions-action`, hämtade och maskerade funktionsnyckeln via `az functionapp keys list` och röktestade `process-image` så att svaret innehöll fyra bildvarianter.

## Kvar att förstå

En rad. Tas upp på onsdagens checkpoint.

## Siktar på VG

Nej. (Gäller bara Cloud 12–13 och Fullstack 19–20.)
