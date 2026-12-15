# Vecka 47 – Headless CMS och integration bakom GraphQL

**Kursmål:** Fullstack 9 (redogöra för headless CMS och dess integration)

## Vad jag förstått

**Headless CMS mot traditionellt CMS och egen databas:** Ett traditionellt CMS levererar färdiga webbsidor där innehåll och design sitter ihop. Ett **headless CMS** saknar däremot det presentationslagret ("huvudet") och levererar bara strukturerad data via API – i Utpost bygger vi själva huvudet i vår Vue-klient. Jämfört med att lägga texter i en tabell i den egna databasen (som vår gamla `body_html` i Postgres) slipper redaktionen mejla en utvecklare och vänta på en deploy för varje stavfel, samtidigt som de får redigeringsgränssnitt, utkast och förhandsgranskning på köpet. Gränsen är enkel: text som människor skriver och läser bor i CMS:et, medan applikationsdata som appen filtrerar, sorterar och joinar på (användare, turer och guidens metadata) stannar i Postgres och MongoDB.

**Hur integrationen ser ut i Utpost:**
- **Innehållsmodellen:** Innehållet delas upp i tydliga fält som beskriver *vad* något är i stället för hur det ska se ut – till exempel `ingress` som eget fält i stället för en fetstilt första rad, `niva` (`info`/`varning`) i stället för färgval och `guideId` för att koppla till rätt rad i Postgres (på samma sätt som referenser mellan innehållstyper undviker duplicering).
- **Rich text som data:** Contentful skickar rich text som ett nodträd (stycken, rubriker, punktlistor och textbitar med märken) i stället för rå HTML. Klienten (`RichText.vue`) renderar riktiga element utan `v-html`, och API:et tvättar dessutom länkar (`safeHref`) så bara `http://`, `https://` och `/` släpps igenom (stoppar `javascript:`-länkar).
- **CMS:et bakom GraphQL-lagret:** Klienten pratar aldrig direkt med Contentful utan går genom vårt eget GraphQL-API. Då stannar nycklarna på servern, vi kan slå ihop Postgres-data och CMS-innehåll i ett anrop, falla tillbaka snyggt vid timeout/nedtid och byta CMS genom att bara skriva om en enda adapterfil.
- **Utkast och förhandsgranskning:** Contentful separerar publicerat innehåll (`cdn.contentful.com` + delivery-nyckel) från utkast (`preview.contentful.com` + preview-nyckel), så besökare bara ser publicerade versioner även när en redaktör har opublicerade ändringar. Förhandsgranskningen måste skyddas i resolvern på servern (`FORBIDDEN` för icke-redaktörer, inte bara en dold kryssruta i UI:t) och aldrig skrivas in i den delade cachen.
- **Cache och webhook:** API:et cachar publicerade svar i 60 sekunder (`CMS_CACHE_SECONDS`), vilket gör att trafiken håller sig långt under gratisnivåns tak på 100 000 API-anrop/månad oavsett antal besökare. När redaktören publicerar skickar Contentful en webhook (`POST /api/cms/webhook`) som tömmer cachen direkt – men bara om den hemliga headern stämmer, så att ingen utifrån kan spam-tömma cachen och bränna upp kvoten.

## Var det syns i mitt arbete

**`api/src/cms/contentful.js`:** Infördes i [PR #93](https://github.com/utpost-team/utpost/pull/93) och byggdes ut i [PR #96](https://github.com/utpost-team/utpost/pull/96) som den enda filen i hela repot som känner till Contentful – med separata delivery- och preview-anrop, 5 s timeout, `safeHref`, `toParagraphs`/`toBlocks` för att översätta Contentfuls nodträd till GraphQL-schemats typer samt cache-lagret som töms av webhooken i [PR #94](https://github.com/utpost-team/utpost/pull/94).

**Innehållsmodellen för guiderna och `docs/decisions/cms.md`:** Innehållstypen `guide` (`guideId`, `ingress` och begränsad rich text i `text`) sattes upp och fylldes med migreringsjobbet `npm run cms:migrate-guides` i [PR #95](https://github.com/utpost-team/utpost/pull/95), och kopplades till `GuideDetailView.vue` utan `v-html` i [PR #96](https://github.com/utpost-team/utpost/pull/96). Hela designen – tabellen över innehållsmodellen för `notis` och `guide`, jämförelsen mot Markdown i repot, gränsen mellan innehåll och data, migrering/kvot samt konsekvenser vid nedtid och CMS-byte – är dokumenterad i `docs/decisions/cms.md` ([PR #97](https://github.com/utpost-team/utpost/pull/97)).

## Kvar att förstå

En rad. Tas upp på onsdagens checkpoint.

## Siktar på VG

Nej. (Gäller bara Cloud 12–13 och Fullstack 19–20.)
