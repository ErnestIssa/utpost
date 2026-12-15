# Vecka 39 – Routing, state med Pinia och Continuous Integration

**Kursmål:** Fullstack 5 (Vue Router, Pinia) · Cloud 3 (CI/CD pipeline)

## Vad jag förstått

**Fullstack 5 (Vue Router):** Till skillnad från React Routers JSX-träd konfigureras Vue Router som en ren array av objekt, vilket gör det enkelt att lägga till `meta`-fält (t.ex. `requiresAuth`), konfigurera lazy loading (`() => import(...)`) och hantera routes programmatiskt när appen växer. I templaten används `<RouterView>` (motsvarar `<Outlet>`) och `<RouterLink>` (`<Link>`), medan `<script setup>` använder `useRouter()` (`useNavigate()`) och `useRoute()` (`useParams()`). Med `props: true` på en route (t.ex. `/guider/:slug`) skickas URL-parametrarna in som vanliga props i stället för att komponenten kopplas hårt till `useRoute()`, vilket gör den mycket enklare att återanvända och enhetstesta utan att mocka routern. `createWebHistory` ger rena URL:er utan `#` (till skillnad från `createWebHashHistory`), men kräver att servern svarar med `index.html` på alla adresser så sidomladdning på en undersida inte ger 404 (samma SPA-fallback som i nginx). En navigation guard (`router.beforeEach`) kan skicka en oinloggad användare från `/profil` till `/logga-in`, men det är bara för användarupplevelsen – riktig säkerhet måste alltid sitta i API:et.

**Fullstack 5 (Pinia):** När `props`/`emit` mellan närliggande komponenter eller `provide`/`inject` nedåt i ett träd inte räcker använder Vue **Pinia** för delat tillstånd (motsvarigheten till Zustand/Redux). En setup store (`defineStore('session', () => { ... })`) ser ut som en composable där `ref` är **state**, `computed` är **getters** och funktioner är **actions**. Destrukturerar man state/getters direkt (`const { user } = useSessionStore()`) tappas reaktiviteten, så man behöver `storeToRefs(store)` – medan actions som `store.login` är vanliga funktioner och inte påverkas. Eftersom storen lever i *appen* (inte i en enskild komponent) ligger datan kvar när en komponent avmonteras, vilket betyder att tester måste skapa en ny `createPinia()` per test för att inte läcka state mellan varandra.

**Cloud 3 (Continuous Integration):** Continuous Integration (bygg, testa, integrera ofta) är en objektiv, isolerad maskin som kör testerna i en ren miljö vid varje ändring – något som *"vi kör testerna lokalt innan merge"* aldrig garanterar på grund av lokala paket, cache och miljövariabler. I GitHub Actions består en **workflow** (`.github/workflows/ci.yml`) av ett eller flera **jobb** som körs på varsin tom virtuell maskin (**runner**, utan koden eller `node_modules` förrän stegen hämtar och installerar dem), uppdelade i sekventiella **steg**. Vi vill trigga på både `pull_request` (fånga fel före merge) och `push` till `main` (fånga konflikter när två separat gröna PR:ar slås ihop). I CI körs alltid `npm ci` (strikt mot `package-lock.json`, aldrig `npm install`) och enbart läsande kontroller som `prettier --check` (aldrig `--write` eller `eslint --fix` som ändrar kod i det tysta). En *required status check* i ett ruleset hindrar merge tills jobbet är grönt – råkar jobbet heta något annat än i rulesetet väntar GitHub förgäves – och *"require branch to be up to date"* säkerställer att branchen testats mot senaste `main` innan merge.

## Var det syns i mitt arbete

**Fullstack 5:** I [PR #40 (`feat(client): add pinia session store with header and login view`)](https://github.com/utpost-team/utpost/pull/40) lade jag till Pinia-storen `client/src/stores/session.js`, kopplade in den i `client/src/main.js`, `AppHeader.vue` och `LoginView.vue`, samt uppdaterade routern i `client/src/router/index.js`.

**Cloud 3:** På M1-workshopen påbörjade Miran pipelinen ([PR #30](https://github.com/utpost-team/utpost/pull/30)) och Andreas färdigställde workflowen, rulesetet och dokumentationen ([PR #32](https://github.com/utpost-team/utpost/pull/32), [PR #34](https://github.com/utpost-team/utpost/pull/34), [PR #35](https://github.com/utpost-team/utpost/pull/35)), så där har jag inga egna commits denna vecka – men jag jobbade direkt mot samma CI-spärrar i mina efterföljande PR:ar.

## Kvar att förstå

En rad. Tas upp på onsdagens checkpoint.

## Siktar på VG

Nej. (Gäller bara Cloud 12–13 och Fullstack 19–20.)
