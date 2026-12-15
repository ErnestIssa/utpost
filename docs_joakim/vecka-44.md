# Vecka 44 – Molnet, leverantörerna och deploy till staging

**Kursmål:** Cloud 1 (redogöra för hostinglösningar som AWS, Azure och Google Cloud)

## Vad jag förstått

**IaaS, PaaS, SaaS och serverless:** Nivåerna handlar om hur mycket av driften man sköter själv och hur mycket man lämnar över till molnleverantören. Med **IaaS** (t.ex. en egen VM med `docker compose`) hyr vi i princip bara datorn och nätverket, vilket gör det lätt att känna igen från lokalt men innebär att vi själva ansvarar för OS-uppdateringar, brandvägg, TLS-certifikat och SSH-nycklar. Med **PaaS** tar leverantören hand om servrar, OS, HTTPS och skalning medan vi bara levererar vår kod eller våra container-images. **SaaS** är färdiga tjänster som vi bara använder, som GHCR för images och GitHub Actions för CI/CD. **Serverless** (som Azure Container Apps i Consumption-läge) är en PaaS-variant där appen skalar ner till noll replicas när ingen trafik finns och vaknar först vid ett anrop, vilket ger 0 kr i tomgångskostnad men i stället en kallstart (~28 s i vår staging när alla fyra containrar startar och databaserna seedas om). Ansvarsgränsen går fortfarande vid vår egen image: Azure patchar värdmaskinen och sköter TLS, men det är vårt ansvar att uppdatera t.ex. `node:22-alpine` i `api`-imagen och rotera hemligheter som `JWT_SECRET`.

**De tre stora – vad som är lika, vad som skiljer och vad det kostar att byta:** Motsvarande container-tjänster hos de tre stora är **Azure Container Apps** (apps/revisioner med replicas), **Google Cloud Run** (services/revisioner) och **AWS ECS på Fargate** (tasks/services). Det som är lika är att alla tre kan köra våra färdiga Docker-images som sidecars med delad `localhost` och stödjer lösenordslös deploy från GitHub Actions via OIDC. Den stora skillnaden är skalning och drifttröskel: både Azure Container Apps och Google Cloud Run skalar till noll och vaknar automatiskt vid anrop, med ungefär samma gratiskvot (180 000 vCPU-s och 360 000 GiB-s per månad, vilket räcker ~28,6 timmar vaken tid för Utposts staging på 1,75 vCPU / 3,5 GiB). AWS ECS på Fargate vaknar däremot inte av sig själv från noll utan kräver mer kringresurser (VPC, subnät, ALB) och kostar löpande dygnet runt (~80 USD/mån). Kostnaden för att byta moln hålls nere eftersom vi bygger och taggar egna images (`sha-<7>`) i CI och skickar in miljöspecifik konfiguration och secrets vid körtid (`API_UPSTREAM`, `DATABASE_URL`, `MONGO_URL`, `JWT_SECRET`). Koden, Dockerfilerna, `nginx.conf.template` och bygg/test-jobben behöver inte ändras alls – vid en flytt byter vi bara `infra/azure/`, `deploy`-jobbet i `ci.yml` och OIDC-kopplingen i GitHub-miljön.

## Var det syns i mitt arbete

**Cloud 1:** I teamrepots `docs/decisions/hosting.md` ([PR #79](https://github.com/utpost-team/utpost/pull/79)) dokumenterade vi hostingvalet i tabellerna *Vad vi faktiskt hyr* (Azure Container Apps Consumption med fyra sidecar-containrar, 0–1 replica, GHCR och GitHub Actions med OIDC, 0 kr i staging) och *Alternativ vi jämförde* (Container Apps mot Azure App Service, Google Cloud Run, AWS ECS på Fargate och en VM med `docker compose`), samt skillnaden mellan staging och produktion och vad som faktiskt låser oss till Azure.

**Deploy-körningen på `main`:** I [PR #78 (`Deploy → Azure staging`)](https://github.com/utpost-team/utpost/pull/78) sattes jobbet `Deploy → Azure staging` upp i `.github/workflows/ci.yml` med OIDC-inloggning mot GitHub-miljön `azure-staging` (utan några Azure-lösenord som secrets). På PR:en stod jobbet som *skipped*, och vid merge till `main` (commit `12f3155`, [körning #109](https://github.com/utpost-team/utpost/actions/runs/41639517274/job/125929752386), 91 s) uppdaterade jobbet `api` och `client` till de redan byggda `sha-12f3155`-imagerna, väntade tills revisionen `utpost-team--sha-12f3155` svarade rätt sha på `/api/health` efter kallstarten och körde röktest mot `/graphql` genom nginx.

## Kvar att förstå

En rad. Tas upp på onsdagens checkpoint.

## Siktar på VG

Nej. (Gäller bara Cloud 12–13 och Fullstack 19–20.)
