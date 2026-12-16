# Kunskapslogg – Ernest Issa

_Utpost · Cloud, CI/CD och arbetsmetodik + Avancerad fullstackutveckling, v. 38–51 2026. PR-nummer avser `utpost-team/utpost` om inget annat sägs. Min fork: `ErnestIssa/utpost`._

## Del 1 – Cloud 1–6

| Kursmål | Post | Var det syns i mitt arbete |
|---|---|---|
| Cloud 1 – hostinglösningar | v. 44 | [PR #111](https://github.com/utpost-team/utpost/pull/111) · `docs/known-issues.md`, `docs/demo.md` |
| Cloud 2 – Serverless Framework | v. 45 | [PR #111](https://github.com/utpost-team/utpost/pull/111) · README Arkitektur (Function i skissen) |
| Cloud 3 – CI/CD-pipeline | v. 39 | [`docs/teknisk-motivering.md`](https://github.com/ErnestIssa/utpost/blob/main/docs/teknisk-motivering.md) (Spärren / `needs`) |
| Cloud 4 – Docker | v. 41 | [PR #111](https://github.com/utpost-team/utpost/pull/111) · README *Kom igång* (compose A/B) |
| Cloud 5 – kvalitetssäkring | v. 40 | Review/merge [#89](https://github.com/utpost-team/utpost/pull/89), [#91](https://github.com/utpost-team/utpost/pull/91), [#92](https://github.com/utpost-team/utpost/pull/92) · teknisk motivering |
| Cloud 6 – teststrategier i CI/CD | v. 40 | [PR #86](https://github.com/utpost-team/utpost/pull/86) · `ProfileView.test.ts`, `session.test.ts` |

## Del 2 – Fullstack 1–9 och 19

| Kursmål | Post | Var det syns i mitt arbete |
|---|---|---|
| Fullstack 1 – Vue-komponenter | v. 38 | [PR #86](https://github.com/utpost-team/utpost/pull/86) · `AppHeader.vue`, `ProfileView.vue` |
| Fullstack 2 – reaktivitet / data i klienten | v. 38 | [PR #86](https://github.com/utpost-team/utpost/pull/86) · store + token i minne |
| Fullstack 3 – formulär och interaktion | v. 38 | [PR #86](https://github.com/utpost-team/utpost/pull/86) · login-flöde mot API, header logga ut |
| Fullstack 4 – ramverk och arbetssätt | v. 38 | [PR #86](https://github.com/utpost-team/utpost/pull/86) · GitHub Flow, PR mot `main` |
| Fullstack 5 – routing och state | v. 39 | [PR #86](https://github.com/utpost-team/utpost/pull/86) · `router/index.js` (`requiresAuth`), auth-store |
| Fullstack 6 – rendering och prestanda | v. 48 | [PR #111](https://github.com/utpost-team/utpost/pull/111) · known-issues (CSR/kallstart), länk till `docs/performance.md` |
| Fullstack 7 – struktur och skalbarhet | v. 48 | [PR #111](https://github.com/utpost-team/utpost/pull/111) · Mermaid-skiss i README |
| Fullstack 8 – säkerhet (auth) | v. 46 | [PR #86](https://github.com/utpost-team/utpost/pull/86) · ingen `localStorage`, skyddade routes |
| Fullstack 9 – testa Vue-klienten | v. 40 | [PR #86](https://github.com/utpost-team/utpost/pull/86) · `ProfileView.test.ts` |
| Fullstack 19 – argumentera för API, databas och säkerhet | v. 49 | [teknisk motivering](https://github.com/ErnestIssa/utpost/blob/main/docs/teknisk-motivering.md) · [PR #111](https://github.com/utpost-team/utpost/pull/111) beslut “byta” + known-issues |

---

## Vecka 38 – Vue-klienten och arbetssätt

**Kursmål:** Fullstack 1 · 2 · 3 · 4

### Vad jag förstått
I Vue bygger man UI av komponenter som får props och reagerar på state. Det jag tog med mig från Utpost är att det som ska överleva sidbyten (inloggning) inte får ligga utspritt i varje vy – då blir det lätt att en vy glömmer att kolla token. Samtidigt ska hemligheter och “är jag inloggad?” inte sparas i `localStorage` om vi har XSS-risk någonstans i appen. Arbetssättet i teamet är GitHub Flow: kort branch, PR, minst en review, grön CI.

### Var det syns i mitt arbete
[PR #86](https://github.com/utpost-team/utpost/pull/86): `AppHeader.vue`, `ProfileView.vue`, auth-store/token, login/utloggning. PR:en gick in på `main` efter review.

### Kvar att förstå
När Pinia-getters vs lokala `ref` är rätt nivå – jag vill bli snabbare på att känna var state “hör hemma”.

---

## Vecka 39 – Routing, state och CI

**Kursmål:** Fullstack 5 · Cloud 3

### Vad jag förstått
**Fullstack 5:** Vue Router kan kräva auth per route (`meta` / `requiresAuth`). Det är bara UX: den riktiga spärren måste sitta i API:et. State för sessionen (token, user) ska vara en källa som headern och guards läser från.

**Cloud 3:** CI är jobb som måste bli gröna innan merge. CD är det som händer efteråt på `main`. Det som gjorde pipelinen begriplig för mig är skillnaden mellan *required checks* (blockerar merge) och `needs:` (hoppar över senare jobb). Det är det jag motiverade i min tekniska motivering: `Image` väntar på Quality/Build/Integration, men inte på Säkerhet/Prestanda.

### Var det syns i mitt arbete
- Fullstack 5: [PR #86](https://github.com/utpost-team/utpost/pull/86) – `client/src/router/index.js`, skyddade routes, auth-state.
- Cloud 3: [docs/teknisk-motivering.md](https://github.com/ErnestIssa/utpost/blob/main/docs/teknisk-motivering.md) – Spärren före deploy, med röd körning [40525111178](https://github.com/utpost-team/utpost/actions/runs/40525111178).

### Kvar att förstå
Hur rulesetet och `needs` samspelar när man lägger till ett nytt jobb – när räcker required check, och när måste det in i `needs`?

---

## Vecka 40 – Tester och kvalitetssäkring

**Kursmål:** Cloud 5 · Cloud 6 · Fullstack 9

### Vad jag förstått
**Cloud 5:** Kvalitet är lager: lint/format/typcheck, tester, säkerhetsskanning, granskning. Inget lager fångar allt. Typkontroll fångar kontrakt; ZAP fångar headers; tester fångar beteende.

**Cloud 6 / Fullstack 9:** En teststrategi säger *vad* som testas *var*. I klienten mockar vi ofta API/urql och testar det användaren ser (laddad/tom/fel). Mina tester runt profil/auth hör hemma där: de bevisar att vyn och storen beter sig, inte att Postgres svarar.

### Var det syns i mitt arbete
- [PR #86](https://github.com/utpost-team/utpost/pull/86) – `ProfileView.test.ts` (och session-tester i samma PR).
- Granskade Säkerhet-dokumentationen och jobbet: [#89](https://github.com/utpost-team/utpost/pull/89), [#91](https://github.com/utpost-team/utpost/pull/91), [#92](https://github.com/utpost-team/utpost/pull/92).

### Kvar att förstå
Hur många integrationstester som är “lagom” innan CI blir för långsam – och vad som hellre ska vara ett komponenttest.

---

## Vecka 41 – Docker / containrar

**Kursmål:** Cloud 4

### Vad jag förstått
Image = paket. Container = paket som kör. Compose knyter ihop postgres, mongo, api och client. Inne i nätverket heter tjänsterna `postgres`/`api`, inte `localhost`. Lokalt har vi två vägar: allt i Docker, eller bara databaserna i Docker och appen med `npm run dev`. Det som skiljer miljöer ska komma från env vid start, inte bakas in i imagen (förutom `GIT_SHA`).

### Var det syns i mitt arbete
[PR #111](https://github.com/utpost-team/utpost/pull/111) – jag skrev om README *Kom igång* så att en ny utvecklare går från klon → `docker compose up --build -d` → `localhost:3001` utan att gissa.

### Kvar att förstå
Multi-stage Dockerfiler på djupet (vad som faktiskt hamnar i slutimagen vs build-steget).

---

## Vecka 44 – Hosting

**Kursmål:** Cloud 1

### Vad jag förstått
Hosting är en skala: VM (du sköter OS) → PaaS/container-plattform (du lämnar image). Vi kör Azure Container Apps som skalar till noll. Det är gratis i kurskvoten, men första anropet tar ~30 s och staging-databaserna seedas om. Det är medvetet för staging, inte samma sak som produktion med managed DB.

### Var det syns i mitt arbete
[PR #111](https://github.com/utpost-team/utpost/pull/111): `docs/known-issues.md` (kallstart + seed om, varför inte kritiskt) och `docs/demo.md` (väck appen före redovisning). Hosting-beslutet vi lutar oss mot: `docs/decisions/hosting.md`.

### Kvar att förstå
OIDC mellan GitHub och Azure mer i detalj – jag förstår *att* vi slipper lagra lösenord, men inte hela federationskedjan.

---

## Vecka 45 – Serverless

**Kursmål:** Cloud 2

### Vad jag förstått
Serverless = lämna en funktion, plattformen skalar per anrop. Serverless Framework som CLI passar AWS Lambda i v4 – inte vår Azure. Därför Azure Functions + `az`/Core Tools hos oss. Poängen i Utpost var att flytta CPU-tung bildomskalning ur API-tråden så health inte köar bakom uppladdningar.

### Var det syns i mitt arbete
[PR #111](https://github.com/utpost-team/utpost/pull/111) – arkitekturskissen i README där `process-image` är en egen del, och demo-schemat som nämner Function-flödet. Beslutsdokumentet: `docs/decisions/serverless.md` (teamets, jag har läst och använt det i demo/rapport).

### Kvar att förstå
Kallstart vs always-ready i pengar – när det faktiskt lönar sig att betala för varma instanser.

---

## Vecka 46 – Säkerhet i klienten

**Kursmål:** Fullstack 8

### Vad jag förstått
En route-guard i Vue stoppar bara navigation. Utan `requireUser` i API:et går det att anropa ändå. Token i `localStorage` är läsbar för XSS; därför la vi den i minne – priset är utloggning vid omladdning. Det är ett medvetet byte, inte en bugg vi glömt.

### Var det syns i mitt arbete
[PR #86](https://github.com/utpost-team/utpost/pull/86) – skyddade routes, auth-state, ingen token i `localStorage`. Står också som betald skuld 18 i `docs/debt.md` och som känd brist (omladdning loggar ut) i `docs/known-issues.md` som jag skrev i #111.

### Kvar att förstå
Refresh-token i httpOnly-cookie – nästa steg enligt `docs/security.md`, jag har inte byggt det än.

---

## Vecka 48 – Prestanda, struktur och skalbarhet

**Kursmål:** Fullstack 6 · Fullstack 7

### Vad jag förstått
**Fullstack 6:** Prestanda i vår pipeline är en budget (Lighthouse) som kan göra jobbet *Prestanda* rött. Vikter är stabila; LCP varierar med runner. CSR betyder tom HTML tills JS+GraphQL är klara – det är renderingsvalet.

**Fullstack 7:** Skissen ska visa vad som pratar med vad och var det kör, inte mappar. Utpost: browser → nginx/Vue → API → Postgres/Mongo/Contentful/Function, plus Actions som deployar.

### Var det syns i mitt arbete
[PR #111](https://github.com/utpost-team/utpost/pull/111) – Mermaid under README *Arkitektur*, known-issues om kallstart/CSR, pekare till `docs/performance.md` och `docs/decisions/rendering.md`.

### Kvar att förstå
När LCP-problem ska lösas med SSR i stället för mer gzip/lazy – tröskeln står i rendering-beslutet (2,5 s), jag vill kunna mäta det själv säkert.

---

## Vecka 49 – Argumentera för val (API, databas, säkerhet)

**Kursmål:** Fullstack 19

### Vad jag förstått
Ett beslut är inte “vi valde X”. Det är: valet, ett alternativ någon i teamet kunde valt, priset, och vad som hade fått oss att byta. För säkerhet i pipelinen skiljer jag på merge-spärr (ruleset) och bygg-spärr (`needs`). För databas: Mongo för turloggar, Postgres för users/guides – priset är två system och `migrate:logs`. För API: GraphQL för vyer, REST för auth/health/upload.

### Var det syns i mitt arbete
- [teknisk motivering](https://github.com/ErnestIssa/utpost/blob/main/docs/teknisk-motivering.md) – Spärren före deploy (eget dokument, eget försvar).
- [PR #111](https://github.com/utpost-team/utpost/pull/111) – fyllde *Vad som hade fått oss att byta* där det saknades, plus known-issues som kopplar hosting/säkerhet till v1.0.

### Kvar att förstå
Att kunna försvara *andras* beslut (t.ex. databas.md) lika säkert som mitt eget – det är det redovisningens följdfrågor tar.
