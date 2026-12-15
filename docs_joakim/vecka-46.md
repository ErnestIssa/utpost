# Vecka 46 – OWASP Top 10 och säkerhet i hela stacken

**Kursmål:** Fullstack 8 (redogöra för OWASP topp 10 inom fullstackutveckling)

## Vad jag förstått

**Vad OWASP Top 10 är och hur den tas fram:** OWASP Top 10 (2025-listan) är en öppen sammanställning av de tio mest kritiska säkerhetsriskerna i webbapplikationer. Listan är inga lösa gissningar utan tas fram utifrån insamlade verkliga sårbarhetsdata (CWE:er/CVE:er) från hundratusentals appar, kombinerat med en branschenkätsbedömning för risker som ännu inte hunnit synas fullt ut i statistiken. I praktiken fungerar den som en checklista för varje endpoint – *vem får, vad kommer in, vad lagras och vad händer när det går fel* – där varje lagat hål bevisas med ett automatiskt test som var rött före fixen (och som kontrollerar både statuskoden och att datan i databasen faktiskt är orörd).

**Fyra risker med exempel ur Utpost och det säkra mönstret:**
- **A01 – Broken Access Control:** Att vara inloggad är inte samma sak som att ha behörighet. I Utpost saknade `DELETE /api/tours/:id` både inloggnings- och ägarkontroll, och `PUT /api/guides/:id` var öppen för alla. Det säkra mönstret är `requireUser` (ger `401` utan token) följt av ägarkontroll mot raden i databasen eller rollkontroll (`requireRole('editor')`), som ger `403` när någon försöker ändra eller ta bort andras data – man litar aldrig på ett användar-id som klienten skickar med.
- **A05 – Injection:** I `GET /api/guides/search` byggdes SQL med strängkonkatenering (`ilike '%${q}%'`), vilket gör att ett enda citattecken i sökordet bryter ut ur strängen och blir SQL-kod. Det säkra mönstret är parametriserade frågor (`$1`), där databasen alltid behandlar värdet som ren data och aldrig som SQL-syntax, kombinerat med server-side validering via Zod-middleware (`validate(schema)`) före routen (frontend-validering är bara UX och kan alltid kringgås).
- **A04 & A07 – Cryptographic / Authentication Failures:** Tidigare lagrade Utpost lösenord som `plaintext:<lösenord>`, returnerade hela användarraden inkl. `password_hash` vid inloggning och signerade JWT:er med 30 dagars giltighetstid utan algoritmlås i `jwt.verify`. Det säkra mönstret är en långsam, saltad hash per användare (`scrypt` + slumpat salt + `timingSafeEqual`), bara publika fält (`publicUser`) i svaret, kortlivad JWT (`1h`) med `algorithms: ['HS256']`, samt att lagra token bara i minnet i klienten i stället för i `localStorage` (skyddar mot XSS-stöld, till priset av utloggning vid sidomladdning).
- **A02 – Security Misconfiguration (och A10):** `app.use(cors())` öppnade API:et med `Access-Control-Allow-Origin: *`, nginx saknade säkerhetsheaders (CSP måste sättas i nginx som serverar HTML/JS – Helmet i API:et räcker inte), `api/Dockerfile` körde som root, och `unhandledRejection` i Express 4 dolde async-fel så anropen hängde. Det säkra mönstret är att ta bort `cors()` (samma origin via nginx), sätta CSP och `nosniff` i varje nginx-`location`, köra som `USER node`, fånga async-fel med `wrap` + central felhanterare, och komplettera testerna med skanning i CI (`npm audit` på beroenden, Trivy på repo/image och ZAP mot den körande appen).

## Var det syns i mitt arbete

**Fullstack 8 – `docs/security.md`:** I teamrepots `docs/security.md` ([PR #92](https://github.com/utpost-team/utpost/pull/92)) finns hela M8-genomgången samlad: hotbild, autentisering, tabellen över samtliga tio OWASP-risker (A01–A10) med fynd, fix och kontroll, Zod-scheman, nginx-headers, skanningsjobbet *Säkerhet* och en ärlig lista över medvetet kvarvarande brister (som avsaknad av rate limiting och säkerhetsloggning).

**PR med röda tester före fixen:** I [PR #85 (`m8-sakrad`)](https://github.com/utpost-team/utpost/pull/85) lades 13 säkerhetstester till i `api/src/routes/routes.test.js` där 10 var röda före fixen ([röd körning](https://github.com/utpost-team/utpost/actions/runs/43198041747) → [grön körning](https://github.com/utpost-team/utpost/actions/runs/43232241869)) – bland annat att `DELETE /api/tours/:id` utan token ger `401` och lämnar turen kvar, att en medlem får `403` på någon annans tur, att lösenordet i databasen är hashat, att `password_hash` aldrig läcker vid login och att ett citattecken i sökningen ger `200` i stället för fel/timeout. På samma sätt verifierades `PUT /api/guides/:id` och borttagen `cors()` i [PR #88](https://github.com/utpost-team/utpost/pull/88) ([röd](https://github.com/utpost-team/utpost/actions/runs/44060708060) → [grön](https://github.com/utpost-team/utpost/actions/runs/44061088248)), och skanningsjobbet *Säkerhet* lades till i [PR #89](https://github.com/utpost-team/utpost/pull/89).

## Kvar att förstå

En rad. Tas upp på onsdagens checkpoint.

## Siktar på VG

Nej. (Gäller bara Cloud 12–13 och Fullstack 19–20.)
