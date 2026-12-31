---
layout: post
title: "(Re)designing Draf Delivery Pipeline"
date: 2026-12-31
tags: [ci, cd, claude, github actions, google play store]
description: "Optimaliseren en ontwerpen van de delivery pipeline van Draf."
---

In mijn vorige post over [de geboorte van Draf]({{ "/2026/12/25/draf/" | relative_url }}) schreef ik over de eerste versie van de app. Wanneer ik mezelf stort op een hobby project dan krijg ik er geen genoeg van, maar waar ik niet goed in ben is vooraf **alles** bedenken wat ik wil. Ik werk bijna persoonlijke sprints van een dagdeel, waarbij na ieder dagdeel er een versie staat waar ik van zou weg kunnen lopen. Geen half-werk, maar zeker ook niet optimaal (qua tokens & tijd). 

De features kwamen er in razendtempo in, tot op het punt dat ik zelfs een Wear OS horloge kon uitrusten met Draf. Regelmatig sporten met Draf leerde mij wat ik vond dat er eerst in moest komen doordat ik zaken echt mistte. Andersom nam ik ook al snel afscheid van features omdat ik er (achteraf dus) het nut niet van in zag (bijvoorbeeld Share Link en bepaalde Social Image varianten). 

## Waar vibe coding de plank nog misslaat

Ontzettend veel gaat goed met de [werkwijze in het Draf-repository](https://github.com/dev-marc/draf/blob/main/.docs/designs/development-workflow.md) die ik ook in [mijn vorige post over de AI-Native SDLC]({{ "/2026/12/25/developing-draf/" | relative_url }}) heb uitgelegd, maar gaandeweg besefte ik mij eigenlijk dat ik nu echt op het terrein van de vibecoders begeef. Ik kijk niet echt naar de Kotlin/Typescript code die eruit komt. Ik ben vooral bezig mezelf te laten grillen en de releases te testen.

Waar ik mij met name aan stoorde was:
- Inconsequente opmaak van schermen 👉 hier moest ik hard op sturen. Waarschijnlijk ook omdat AI braaf uitvoert wat je vraagt, maar bepaalde consistentie in de opmaak negeert. Ik ga nog experimenteren met een UX rol die dit moet gaan bewaken voor mij
- De complete madness aan workflows/deployments in GitHub 👉 ook omdat ik na een aantal versies wel vond dat ik ook een Google Play Store integratie wilde. De app heeft het Android-pakket `run.draf.app` in [app.config.ts](https://github.com/dev-marc/draf/blob/main/src/app/app.config.ts).

## Uit de Github Actions Jungle ...

Toen ik de Google Play Store stappen had geintegreerd en eens keek naar de repo, werd ik wat verdrietig. Wat een hoop workflows, wat een hoop een geskipte runs/stappen in die workflows. Wat deed iedere workflow nu eigenlijk precies en waar was hij verantwoordelijk voor? Wanneer werd hij getriggerd?

De workflows zijn een resultaat van je werkwijze. Als je onvoldoende nadenkt hoe je versies bij gebruikers landen dan krijg je een wirwar van workflows en een merge naar main moet er maar voor zorgen dat alles goed komt. Op dit terrein wilde ik even uit de vibe-coding-mindset stappen.

## Wat doet een build workflow?

Wanneer een build workflow ook verantwoordelijk wordt voor het plaatsen van nieuwe screenshots op de Google Play Store heb je al een pijnpunt te pakken. Deze stappen zijn namelijk alleen nodig wanneer je daadwerkelijk een update in de app store wilt plaatsen. Het is dus inefficiënt, kost tijd, en het hoort niet bij een build workflow, maar bij een release workflow. AI lijkt vooral veel aan elkaar te knopen in één workflow.

Voor de eerste releasemodus waren testen, bouwen, signeren, uitgeven op GitHub, publiceren naar de closed test van Google Play en het plaatsen van screenshots in één workflow samengevoegd:

```mermaid
flowchart LR
    PR["Pull request"] --> TEST["Test app"]
    MAIN["Push naar main"] --> TEST
    TEST --> BUILD["Bouw APK/AAB"]
    BUILD --> PACKAGES["Controle packages"]
    BUILD --> SECURITY["Controle eigen code"]
    PACKAGES --> RELEASE["GitHub Release"]
    SECURITY --> RELEASE
    RELEASE --> STORE["Closed test in Google Play"]
    RELEASE --> SITE["Project Website"]
    RELEASE --> CLEAN["Oude releases opschonen"]
```

Daarnaast werkte ik met [environments binnen GitHub](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets#using-secrets-in-an-environment) om geen generieke repository secrets te hebben. Om eerlijk te zijn heb ik in het begin de namen aangehouden die Claude mij als suggestie gaf. Hetzelfde gold voor de workflows. Het resultaat: veel cryptische namen.

De workflownamen waren niet altijd even duidelijk. De oude workflow [`publish-android-app.yml`](https://github.com/dev-marc/draf/blob/main/.github/workflows/publish-android-app.yml) bouwde en signeerde de app, maakte een GitHub-release, stuurde hem naar de closed test en publiceerde de Project Website. [`publish-google-play-store-listing.yml`](https://github.com/dev-marc/draf/blob/main/.github/workflows/publish-google-play-store-listing.yml) controleerde screenshots en teksten, vergeleek ze met de listing en kon ze naar Google Play sturen. [`publish-cloud-api.yml`](https://github.com/dev-marc/draf/blob/main/.github/workflows/publish-cloud-api.yml) publiceerde daarna de API en controleerde of deze antwoordde.

Die scheiding maakt de verantwoordelijkheden zichtbaar:

| Workflow | Verantwoordelijkheid |
|---|---|
| Build Android App | Unit tests en build van `Draf PR` voor een pull request |
| Build Cloud API | Tests en build van de Cloud API |
| Build Play Store Assets | Screenshotassets en storeteksten bouwen en controleren |
| Integration Test Cloud API | Een herstel-, restore- en deletecyclus met de trial-omgeving |
| Publish Play Store (alpha) | Signeren, GitHub-release, closed test en storeassets |
| Publish Cloud API | Publiceren naar `cloud.draf.run` |
| Publish Project Website | Publiceren naar `draf.run` |

Daarnaast controleren de security-workflows de eigen code en externe packages. De oude namen en de redenen om ze te veranderen staan in [intent-029](https://github.com/dev-marc/draf/blob/main/.docs/intents/intent-029-workflow-names/intent.md).

## Opschonen begint bij je (team's) werkwijze

Maar hoe doorloopt een versie van feature naar telefoon/horloge nu het proces? Aanvankelijk werkte ik feature-per-branch maar kwam er met de Google Play Store integratie achter dat dat niet handig was. Iedere geopende PR betekende een versie terwijl het fijner is om een aantal wijzigingen/features te consolideren binnen een versie zodat je meer controle hebt over de versie die naar de Google Play Store gaat. 

Ik besloot dus de werkwijze aan te passen:

1. Intent koppelen aan een volgende versie (bv `1.4.2`)
2. Na goedkeuring intents/mockups een branch aanmaken [`v1.4.2/strava-import`](https://github.com/dev-marc/draf/tree/v1.4.2/strava-import)
3. Na uitwerking door een Claude Code Cloud sessie een [pull request naar `v1.4.2/main`](https://github.com/dev-marc/draf/pull/47)
4. Build APK, Cloud API
5. Handmatig testen *feature* via APK
6. Squash merge naar `v1.4.2/main`

Herhaal bovenstaande stappen voor nieuwe andere features, tot dat een versie release waardig is

1. Open PR van v1.4.2/main naar main
2. Build APK, Build Cloud API, integratie tests, Build Play Store assets (screenshots + release notes)
3. Handmatig testen *versie* via APK
4. Squash merge naar `v1.4.2/main` naar `main`
5. Build & Sign APK, Build Cloud API, Publish Play Store App & Assets, Publish Project Website, [Create GitHub Release](https://github.com/dev-marc/draf/releases)

Resultaat: de nieuwe versie in de App Store met bijgewerkte screenshots en release notes (nadeel van Alpha release is dat de screenshots voor de productie uitlopen, mocht Draf ooit groot worden dan pakken we dat aan). Nieuwe screenshots en APK build op de projectwebsite. 

Toch wel vet dat je dit middels een workflow kunt realiseren. Normaal zou dit werk van meerdere mensen zijn (oei, voel me een 'claudezak').

Voor een volledig overzicht van alle flows die draaien verwijs ik graag naar de [workflows-sectie van de README](https://github.com/dev-marc/draf#workflows).



