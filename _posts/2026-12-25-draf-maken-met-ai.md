---
layout: post
title: "Draf maken met AI: van Squad naar een gepersonaliseerde AI-Native SDLC"
date: 2026-12-25
tags: [ai, claude, squad, sdlc]
description: "Wat ik leerde van het bouwen van Draf met AI-agents: van Squad naar een gepersonaliseerde AI-Native SDLC."
---

## Het startte met Squad ...

Eén van mijn favoriete podcasts ([.NET Rocks!](https://www.dotnetrocks.com/)) had al een aantal keer aandacht besteed aan [Squad](https://github.com/bradygaster/squad), een AI-agent dispatch tool. Een set aan instructies die AI-coding tools zich laat gedragen alsof ze een dedicated ontwikkelteam zijn. Je kunt zelf kiezen welke rollen je in je team wilt: tester, UX designer, front-end developer etc. Ik wilde eens proberen hoe dit zou werken, de "Hello World" was duidelijk maar leert mij vaak niets over de werking bij een echt project. Maar wat voor project dan? Als er één ding is wat zeker is, is dat we met AI coding agents dingen kunnen maken buiten onze comfort zone. Het werd [Draf: the privacy-first run tracking app]({{ "/2026/12/25/geboorte-van-draf/" | relative_url }}).

## Eerste stappen: Ontwikkelen met Squad kon mij nog niet enthousiasmeren

Ik maakte een repo en startte met Squad om de eerste stappen te zetten. Hoewel het er indrukwekkend uitziet, had ik in het begin niet het gevoel dat al deze AI-agents in andere rollen veel toevoegden, behalve dan dat ze veel tokens consumeren in onderlinge 'Design Reviews' nadat ik weer eens een halfbakken prompt had gegeven.

![Squad team activity: een bord met de kolommen Queued, In progress en Done waarop AI-agents in verschillende rollen input leveren voor het ontwerp van Draf]({{ "/assets/images/draf-maken-met-ai/squad-team-activity.png" | relative_url }})

Het was ook lastig grip te krijgen op wat er allemaal gebeurde. Langlopende agents die maar niet leken af te ronden, vertraagden het proces enorm. Als je nog in een creatieve fase van een nieuw project zit, heb je meer aan kortere iteraties. Daarnaast miste ik toch wel het idee van een intent waarover nagedacht is (voor zover mogelijk) als startpunt voor iedere wijziging.

Omdat het tokengebruik zo snel ging en ik de werkwijze niet echt goed geadopteerd kreeg, besloot ik maar om terug te vallen op de AI-Native SDLC die ik in [mijn vorige project]({{ "/2026/10/24/software-engineering-met-agentic-ai-is-geweldig-voor-seniors/" | relative_url }}) heb toegepast.

## Gepersonaliseerde AI-Native SDLC

Bij het [vorige project]({{ "/2026/10/24/software-engineering-met-agentic-ai-is-geweldig-voor-seniors/" | relative_url }}) merkte ik dat ik niet altijd aandacht besteedde aan de specs en de plannen. Wanneer de prompt goed was samengevat door de AI, keek ik niet meer naar deze stappen. Ze voelden dan ook al snel overbodig. Omdat ik het creatieve proces wilde versnellen, besloot ik een aantal aanpassingen te doen:

* Alleen de intent blijft over (geen spec, plan)
* Inzetten van de [grill skill](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) voor het fine-tunen van de Intent
* Claude toegang geven tot het [GitHub project](https://github.com/dev-marc/draf)
* Iedere Intent wordt een PR die wordt gereviewed. De omschrijving bevat expliciet de zaken die ik wil zien: wat zijn relevante code snippets, welke tests zijn toegevoegd, welke dependencies zijn erbij gekomen
* Er zijn twee subagents: reviewer en tester
* Als je privacy-first zegt te zijn, moet de security echt wel op orde zijn.

## Bevindingen

Het blijft nog steeds moeilijk om te bevatten hoe snel software development nu gaat en hoe anders het is. Een paar dagen lekker "engineeren" geeft je nu niet alleen een paar schermen, API-endpoints en databasetabellen, maar een 'compleet' product: app, platform, release pipelines.

De kennis die ik inbreng zit minder op codeniveau, maar meer op het gebied van cloud, UX, en de mogelijkheden die er zijn om goedkoop een app als Draf te lanceren. Wanneer je een idee aandraagt, helpt AI ook met het scherpstellen (de [grill skill](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md) helpt daar enorm bij). 

Jezelf als Software Engineer overbodig voelen kwam hard binnen met het besef dat AI voorstelde dat ik zelf zaken ging uitprogrammeren, en ik dacht: dit is helemaal niet efficiënt en daar heb ik geen zin in. Mijn enthousiasme voor code en architectuur is er nog steeds, maar wanneer je in een creatieve mindset zit, wil je visuele resultaten kunnen beoordelen, en door telkens goed onder de motorkap te kijken, vertraag je die creatieve iteraties. 

De GitHub-inrichting is behoorlijk complex, en voor de niet-software-engineer lastig te begrijpen. 

## De toekomst

'Iets' creëren was nog nooit zo makkelijk en goedkoop. Voor veel mensen lag software maken buiten de comfortzone, maar in deze tijden van overvloed zijn die drempels er niet meer. Toch heb ik minder vertrouwen in de toekomst. 

De afhankelijkheid van AI-coding tools als Claude Code betekent veel voor de toekomstige Software Engineer.

Wat als de modellen heel duur worden? Wat als we, als Europeanen, geen toegang meer krijgen tot de frontier models (ik moet nog eens serieus aan de slag met Mistral)? Eigenlijk verwacht ik dat tools als GitHub, die echt essentieel zijn bij het realiseren van software, uiteindelijk ook geen gratis tiers meer gaan aanbieden. De complexe features en hoeveelheid compute die ik nu gebruik bij het builden van Draf zullen ook op een dag betaald moeten gaan worden.

Misschien hebben we straks minder vrijheid, minder capaciteit en minder ondersteuning om toffe softwareprojecten te realiseren. 

In de praktijk zie ik nog wel vreemde uitkomsten van niet-software-engineers die AI-coding agents gebruiken om hun Excel-projecten te vervangen, maar ik kan niet anders dan concluderen dat ik met deze tools eindelijk de [10x developer](https://www.construx.com/blog/the-origins-of-10x-how-valid-is-the-underlying-research/) ben geworden (misschien wel 100x) en nog steeds voel ik een enorm ongemak. Ook omdat ik in het onderwijs nog steeds vol overgave aandacht besteed aan "leren programmeren".
