# Vecka 38 – Vue-grunder, reaktivitet och trunk-baserat arbetssätt

**Kursmål:** Fullstack 5 (Vue, komponenter och reaktivitet) · Arbetssätt och Git (M0)

## Vad jag förstått

**Vue och reaktivitet:** Vue har många likheter med React men fungerar annorlunda under huven. I stället för att köra om hela komponentfunktionen vid `setState` fångar Vue läsningar och ändringar via JavaScript-proxys/getters på reaktiva objekt, så ramverket vet exakt vilken del av templaten som berörs. För primitiva värden (som en siffra) behövs `ref(0)` som lindar in värdet i ett objekt med `.value` i JavaScript-koden, medan templaten packar upp `.value` automatiskt. `reactive` fungerar bara på objekt (t.ex. ett samlat formulärtillstånd) och tappar reaktivitet om man destrukturerar det, så `ref` är det säkrare förstahandsvalet – särskilt när hela värdet ska kunna bytas ut. `computed` liknar `useMemo` men spårar sina beroenden automatiskt utan manuell dependency-array och garanterar cachning tills något beroende ändras. På samma sätt eliminerar `watchEffect` klassiska *"glömde en dependency"*-buggar från Reacts `useEffect` genom att automatiskt spåra allt reaktivt som läses, medan `watch` används när man vill lyssna explicit på en specifik källa (och se gammalt mot nytt värde).

**Single File Components och direktiv:** En Vue-komponent är en Single File Component (`.vue`) med upp till tre block: `<script setup>`, `<template>` och `<style>`. `<script setup>` är ett kompilatormakro (inte vanlig JS) där allt på toppnivå exponeras automatiskt till templaten och makron som `defineProps` och `defineEmits` måste stå på toppnivå utan import; att deklarera events med `defineEmits` ger ett tydligt och typat kontrakt för hur barnet pratar uppåt i stället för lösa callback-props. I HTML-templaten skiljer sig `v-if` (monterar och avmonterar elementet i DOM:en) från `v-show` (växlar bara `display: none`, bättre vid tät växling), och `v-for` kräver en stabil `:key` (id, inte listindex) – annars följer lokalt tillstånd fel rad när listan sorteras om.

**Arbetssätt och Git:** Vi valde **trunk-based development** framför **GitFlow**. Den avgörande skillnaden är grenlängden: GitFlow har långlivade grenar (`develop`, `release`, `hotfix`) som leder till tunga merge-konflikter, medan trunk-based innebär korta feature-grenar direkt mot `main` och täta, små PR:ar – mycket bättre för ett team på fyra som vill leverera och deploya ofta. `git rebase` flyttar om mina commits ovanpå senaste `main` och ger en ren, linjär historik utan onödiga merge-commits, men eftersom rebase skriver om historiken (nya commit-id:n) får man aldrig rebasa en publik eller delad gren som andra redan hämtat.

## Var det syns i mitt arbete

**Skuldinventering och arbetssätt (M0):** Jag och Andreas satt i sex timmar och gick igenom Utpost fil för fil för att inventera den tekniska skulden, vilket dokumenterades i `docs/debt-original-notes.md` och `docs/debt.md` ([PR #2](https://github.com/utpost-team/utpost/pull/2)). Samtidigt satte teamet upp arbetsöverenskommelsen med trunk-based development, PR-mall och `CODEOWNERS` ([PR #1](https://github.com/utpost-team/utpost/pull/1), [PR #27](https://github.com/utpost-team/utpost/pull/27)), och i Vue-labben (`utpost-vue`) övade vi på SFC, reaktivitet och komponentkontrakt innan klienten lyftes in i teamrepot.

## Kvar att förstå

Då jag känner mig lite rostig på React är det också en liten uppförsbacke att lära sig Vue – särskilt när reaktivitet tappas vid destrukturering – men det tar väl sig.

## Siktar på VG

Nej. (Gäller bara Cloud 12–13 och Fullstack 19–20.)
