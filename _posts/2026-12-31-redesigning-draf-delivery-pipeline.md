---
layout: post
title: "(Re)designing Draf Delivery Pipeline"
date: 2026-12-31
tags: [ci, cd, claude, github actions, google play store]
description: "Optimaliseren en ontwerpen van de delivery pipeline van Draf."
---

In mijn vorige post over [de geboorte van Draf]({{ "/2026/12/25/draf/" | relative_url }}) schreef ik over de eerste versie van de app. Wanneer ik mezelf stort op een hobbyproject dan krijg ik er geen genoeg van, maar waar ik niet goed in ben, is vooraf **alles** bedenken wat ik wil. Ik werk bijna in persoonlijke sprints van een dagdeel, waarbij er na ieder dagdeel een versie staat waar ik van zou kunnen weglopen (ofwel, het is een volwaardige versie). Geen half werk, maar zeker ook niet optimaal (qua tokens & tijd). 

De features kwamen er in razend tempo in, tot op het punt dat ik zelfs een Wear OS-horloge kon uitrusten met Draf. Regelmatig sporten met Draf leerde mij wat ik vond dat er eerst in moest komen doordat ik zaken echt miste. Andersom nam ik ook al snel afscheid van features omdat ik er (achteraf dus) het nut niet van inzag (bijvoorbeeld Share Link en bepaalde Social Image-varianten). 

_Draf genereert op de telefoon "Social Images". De gebruiker kan instellen welk design, welke metrieken en welk deel van de route hij/zij wil delen. Geen server is hiervoor nodig._

<div class="image-row image-row-small">
  <figure>
    <img src="{{ '/assets/images/refactoring-draf-delivery-pipeline/wear-os-alpha-test.png' | relative_url }}" alt="Wear OS-scherm van Draf met een lokale hardlooproute en sessiestatistieken">
    <figcaption>Social Image Style: Foto</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/refactoring-draf-delivery-pipeline/mtb-route-rucphen.png' | relative_url }}" alt="MTB-route rond Rucphen in de Draf-app">
    <figcaption>Social Image Style: Kaart</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/refactoring-draf-delivery-pipeline/draf-testrun-2.png' | relative_url }}" alt="Draf-testrun met een contourkaart en sessiestatistieken">
    <figcaption>Social Image Style: Echo</figcaption>
  </figure>
</div>

## Waar vibe coding de plank nog misslaat

Ontzettend veel gaat goed met de [werkwijze die ik hanteer in de Draf-repository](https://github.com/dev-marc/draf/blob/main/.docs/designs/development-workflow.md) die ik ook in [mijn vorige post over de AI-Native SDLC]({{ "/2026/12/25/developing-draf/" | relative_url }}) heb uitgelegd, maar gaandeweg besefte ik eigenlijk dat ik me nu echt op het terrein van de vibecoders begeef. Ik kijk niet echt naar de Kotlin-/TypeScript-code die eruit komt. Ik ben vooral bezig mezelf te laten grillen en de releases te testen.

Toch waren er twee aandachtspunten waarbij ik uit de vibe-coding-vibe wilde stappen.

### Bad Vibe #1 - Inconsistente opmaak
Hier moest ik hard op sturen. Waarschijnlijk ook omdat AI braaf uitvoert wat je vraagt, maar bepaalde consistentie in de opmaak niet bewust meeneemt. Ik ga nog experimenteren met een UX-rol die dit moet gaan bewaken voor mij.

_Voor: de oorspronkelijke statistieken waren opgedeeld in verschillende en minder consistente weergaven_.
<div class="image-row image-row-small">
  <figure>
    <img src="{{ '/assets/images/refactoring-draf-delivery-pipeline/statistics-before-distance.png' | relative_url }}" alt="Oude statistiekweergave met afstand en duur per type">
  </figure>
  <figure>
    <img src="{{ '/assets/images/refactoring-draf-delivery-pipeline/statistics-before-gear.png' | relative_url }}" alt="Oude statistiekweergave met uitrusting">
  </figure>
</div>
_Na: de lijsten met uitrusting en labels zijn op dezelfde manier opgebouwd_.
<div class="image-row image-row-small">
  <figure>
    <img src="{{ '/assets/images/refactoring-draf-delivery-pipeline/statistics-after-gear.png' | relative_url }}" alt="Nieuwe consistente statistiekweergave met uitrusting">
  </figure>
  <figure>
    <img src="{{ '/assets/images/refactoring-draf-delivery-pipeline/statistics-after-labels.png' | relative_url }}" alt="Nieuwe consistente statistiekweergave met labels">
  </figure>
</div>

### Bad Vibe #2 - Workflow Madness 

Na een aantal versies vond ik dat ik ook een [Google Play Store](https://play.google.com/store/apps/details?id=run.draf.app)-integratie wilde en toen ik hiervoor de stappen had geïntegreerd en eens keek naar de repo, werd ik wat verdrietig. Wat een hoop workflows, wat een hoop geskipte runs/stappen in die workflows. Wat deed iedere workflow nu eigenlijk precies en waar was hij verantwoordelijk voor? Wanneer werd hij getriggerd?

![GitHub Actions-run van Publish Android App voor een pull request, waarin de jobs voor codescan, release, closed test, website en opruimen zijn geskipt]({{ "/assets/images/refactoring-draf-delivery-pipeline/workflow-skipped-jobs.png" | relative_url }})
_Voorbeeld van workflow met veel geskipte steps._

De workflows zijn een resultaat van je werkwijze. Als je onvoldoende nadenkt over hoe je versies bij gebruikers landen, dan krijg je een wirwar van workflows en een merge naar main moet er maar voor zorgen dat alles goed komt. Tijd om uit de vibecodingmindset te stappen ...

## Back to Basics: wat is het doel van een Buildworkflow?

Wanneer een buildworkflow ook verantwoordelijk wordt voor het plaatsen van nieuwe screenshots op de Google Play Store heb je al een pijnpunt te pakken. Deze stappen zijn namelijk alleen nodig wanneer je daadwerkelijk een update in de appstore wilt plaatsen. Het is dus inefficiënt, kost tijd, en het hoort niet bij een buildworkflow, maar bij een releaseworkflow. AI lijkt vooral veel aan elkaar te knopen in één workflow.

Voor mijn aanpassingen waren testen, bouwen, signeren, uitgeven op GitHub, publiceren naar de closed test van Google Play en het plaatsen van screenshots in één workflow samengevoegd: te veel verantwoordelijkheden dus.

![Eerste releaseworkflow: open pull requests en pushes naar main voeren tests uit, waarna de app wordt gebouwd, gecontroleerd en als release naar GitHub, Google Play en de projectwebsite gepubliceerd wordt.]({{ "/assets/images/refactoring-draf-delivery-pipeline/first-release-workflow.svg" | relative_url }})

Daarnaast werkte ik met [environments binnen GitHub](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets#using-secrets-in-an-environment) om geen generieke repository secrets te hebben. Om eerlijk te zijn heb ik in het begin de namen aangehouden die Claude mij als suggestie gaf. Hetzelfde gold voor de workflows. Het resultaat: veel cryptische namen die de lading van de workflow of environment niet dekten. 

## Structuur aanbrengen begint bij je (team's) werkwijze

Maar hoe doorloopt een versie van feature naar telefoon/horloge nu het proces? Aanvankelijk werkte ik feature-per-branch maar kwam er met de Google Play Store-integratie achter dat dat niet handig was. Iedere geopende PR betekende een versie terwijl het fijner is om een aantal wijzigingen/features te consolideren binnen een versie zodat je meer controle hebt over de versie die naar de Google Play Store gaat. 

Ik besloot dus de werkwijze aan te passen:

1. Intent koppelen aan een volgende versie (bijv. `1.4.2`)
2. Na goedkeuring intents/mockups een branch aanmaken [`v1.4.2/strava-import`](https://github.com/dev-marc/draf/tree/v1.4.2/strava-import)
3. Na uitwerking door een Claude Code Cloud-sessie een [pull request naar `v1.4.2/main`](https://github.com/dev-marc/draf/pull/47)
4. Build APK, Cloud API
5. Handmatig testen *feature* via APK
6. Squash merge naar `v1.4.2/main`

Herhaal bovenstaande stappen voor andere nieuwe features, totdat een versie releasewaardig is

1. Open PR van v1.4.2/main naar main
2. Build APK, Build Cloud API, integratietests, Build Play Store-assets (screenshots + release notes)
3. Handmatig testen *versie* via APK
4. Squash merge van `v1.4.2/main` naar `main`
5. Build & Sign APK, Build Cloud API, Publish Play Store App & Assets, Publish Project Website, [Create GitHub Release](https://github.com/dev-marc/draf/releases)

Resultaat: de nieuwe versie in de Play Store met bijgewerkte screenshots en release notes (nadeel van een alpha-release is dat de screenshots op productie vooruitlopen, mocht Draf ooit groot worden, dan pakken we dat aan). Nieuwe screenshots en APK build op de projectwebsite. 

![Overzicht van het Draf-sportplatform met de kaart, de huidige hardloopsessie, stappen, activiteiten, instellingen en de maandoverzichten.]({{ "/assets/images/refactoring-draf-delivery-pipeline/draf-app-overview.png" | relative_url }})
_Automatisch gegenereerde screenshots voor de Play Store_

Toch wel vet dat je dit middels een workflow kunt realiseren. Normaal zou dit werk van meerdere mensen zijn (oei, voel me een 'claudezak').

Voor een volledig overzicht van alle flows die draaien, verwijs ik graag naar de [workflows-sectie van de README](https://github.com/dev-marc/draf#workflows).


Happy engineering! 👋

