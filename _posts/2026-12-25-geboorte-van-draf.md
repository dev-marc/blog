---
layout: post
title: "Geboorte van Draf: the privacy-first run tracking app"
date: 2026-12-25
tags: [running, ai, privacy, claude]
description: "Hoe ik in de kerstvakantie met AI-agents Draf bouwde, een privacy-first hardloopapp, en wat ik daarvan leerde."
---


# Geboorte van Draf: the privacy-first run tracking app

Kerstvakantie, een takenlijst voor werk waar nog best wat op staat, maar ik kies ervoor om dit deels naast mij neer te leggen en aan iets te werken waar ik zelf tijd in wil steken. En vanuit de behoefte om iets te leren ontstond de behoefte om iets te maken. Echte projecten werken het beste ...

## Het startte met Squad ...

Eén van mijn favoriete podcasts ([.NET Rocks!](https://www.dotnetrocks.com/)) had al een aantal keer aandacht besteed aan [Squad](https://github.com/bradygaster/squad). Een set aan instructies die AI-coding tools zich laat gedragen alsof ze een dedicated ontwikkelteam zijn. Je kunt zelf kiezen welke rollen je in je team wilt: tester, UX designer, front-end developer etc. Ik wilde eens proberen hoe dit zou werken, de "Hello World" was duidelijk maar leert mij vaak niets over de werking bij een echt project.

## Waarom niet mijn eigen Strava?

Ik hou van hardlopen en maak hiervoor gebruik van verschillende platformen. Polar: vanwege mijn smartwatch, Strava: want dat was de eerste en bevat dus nu mijn volledige hardloophistorie (er is iets met hardlopers en statistieken...). Verder gebruik ik geen sociale functies van Strava. Ik volg niemand, geef niets om segmenten of leaderboards en zit ook niet te wachten op kudos van vreemden. 

## Wat is het grootste pijnpunt van Strava?

Dit is geen aanklacht tegen Strava. Strava is geweldig, ze waren de eerste, het platform is door alle jaren heen vrijwel foutloos (onlangs ervoer ik pas de eerste echte bug), en zelfs voor cheapskates zoals ik die op het Free-abonnement blijven, biedt Strava voldoende functies. 

Met alle AI-coding power die we nu hebben, wilde ik aanvankelijk mijn eigen Strava realiseren als leerproject, maar gaandeweg realiseerde ik mij dat ik misschien wel het grootste pijnpunt van Strava zou kunnen aanpakken. 

Het probleem met platformen als Strava en Polar is dat ze gigantisch veel data verzamelen. In deze tijd van AI-hacks is dat een goudmijn, en dat heeft Strava ook eerder [in verlegenheid gebracht](https://techcrunch.com/2018/01/28/strava-exposes-military-bases/). Het verbaast mij telkens hoeveel mensen alles open en bloot op Strava plaatsen, soms zelfs zonder dat ze het doorhebben. Thuisadressen, tijdstippen waarop je gaat sporten: het is voor iedereen te zien als je het niet goed afschermt. 

De naïviteit die ik ook als Software Engineer had in het verleden t.a.v. data verzamelen en het gebrek aan ethiek in ons vakgebied herkende ik ook in het verhaal dat Felienne Hermans (lees haar [nieuwsbrief](https://www.felienne.nl/)) deelde in de [podcast van NRC Het Uur](https://podcasts.apple.com/nl/podcast/felienne-hermans-de-geest-van-ai-kan-nog-terug-in/id1643003287?i=1000806948340). We denken te weinig na over de consequenties van al die keuzes voor anderen.

## Let's name it: Draf

Tja, naming things, ook een leuk onderdeel van een nieuw project waar je energie van kan krijgen, dus ik ging op zoek naar een leuke naam. Al snel ging ik op zoek naar vertalingen van "hardlopen" in andere talen. In het Afrikaans wordt het woord draf gebruikt en dit woord vond ik het leukste: lekker kort, in West-Brabant is "d'raf" liggen, ook iets wat mij overkomt na een hardloopwedstrijd. Ik vond Draf dus kort, grappig, en [Draf.run](https://draf.run) was ook nog vrij.

## Eerste stappen: Ontwikkelen met Squad kon mij nog niet enthousiasmeren

Ik maakte een repo en startte met Squad om de eerste stappen te zetten. Hoewel het er indrukwekkend uitziet, had ik in het begin niet het gevoel dat al deze AI-agents in andere rollen veel toevoegden, behalve dan dat ze veel tokens consumeren in onderlinge 'Design Reviews' nadat ik weer eens een halfbakken prompt had gegeven. 

![Squad team activity: een bord met de kolommen Queued, In progress en Done waarop AI-agents in verschillende rollen input leveren voor het ontwerp van Draf]({{ "/assets/images/geboorte-van-draf/squad-team-activity.png" | relative_url }})

Het was ook lastig grip te krijgen op wat er allemaal gebeurde. Langlopende agents die maar niet leken af te ronden, vertraagden het proces enorm. Als je nog in een creatieve fase van een nieuw project zit, heb je meer aan kortere iteraties. Daarnaast miste ik toch wel het idee van een intent waarover nagedacht is (voor zover mogelijk) als startpunt voor iedere wijziging.

Omdat het tokengebruik zo snel ging en ik de werkwijze niet echt goed geadopteerd kreeg, besloot ik maar om terug te vallen op de AI-Native SDLC die ik in [mijn vorige project]({{ "/2026/10/24/software-engineering-met-agentic-ai-is-geweldig-voor-seniors/" | relative_url }}) heb toegepast.

## My personal AI-Native SDLC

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

Wat als de modellen heel duur worden? Wat als we, als Europeanen, geen toegang meer krijgen tot de frontier models (ik moet nog eens serieus aan de slag met Mistral)? Eigenlijk verwacht ik dat tools als GitHub, die echt essentieel zijn bij het realiseren van software, uiteindelijk ook geen gratis tiers meer gaan aanbieden. De complexe features en hoeveelheid compute die ik nu gebruik bij het builden van Draf zullen ook op een dag betaald moeten gaan worden.

Misschien hebben we straks minder vrijheid, minder capaciteit en minder ondersteuning om toffe softwareprojecten te realiseren. 

In de praktijk zie ik nog wel vreemde uitkomsten van niet-software-engineers die AI-coding agents gebruiken om hun Excel-projecten te vervangen, maar ik kan niet anders dan concluderen dat ik met deze tools eindelijk de [10x developer](https://www.construx.com/blog/the-origins-of-10x-how-valid-is-the-underlying-research/) ben geworden (misschien wel 100x) en nog steeds voel ik een enorm ongemak. Ook omdat ik in het onderwijs nog steeds vol overgave aandacht besteed aan "leren programmeren".

## ... en Draf?

Ik zal niet zeggen dat Draf het niveau van en feature parity met Polar en Strava heeft. Hartslaganalyse, running index en hardwareondersteuning zitten er voorlopig nog niet in. Voorlopig werkt het ook alleen op Android, en alleen via een APK. De Google Play Store verwacht dat je veel bètatesters meeneemt voor je [publiek wordt toegelaten](https://support.google.com/googleplay/android-developer/answer/14151465): ongetwijfeld heeft dit met de hoeveelheid AI-gegenereerde apps te maken.

### Wat Draf wel heeft

* Tracken en inzien van je runs, ook op de kaart (met dank aan [OpenStreetMap](https://www.openstreetmap.org/))
* Backup & restore maken van je runhistorie (encrypted)
* Delen van een (geanonimiseerde) run via een tijdelijke link
* Een website met informatie over hoe je een APK installeert 
* Een [open-source codebase](https://github.com/dev-marc/draf) en je bent vrij om mee te testen en issues aan te dragen

<figure style="max-width: 300px; margin: 0 auto 15px">
  <img src="{{ '/assets/images/geboorte-van-draf/app-activity.webp' | relative_url }}" alt="Het activiteitenscherm van de Draf-app: een run van 22,09 km met tijd, tempo en de route op de kaart">
  <figcaption><em>Een run in de Draf-app</em></figcaption>
</figure>

<div class="image-row">
  <figure>
    <img src="{{ '/assets/images/geboorte-van-draf/website-home.png' | relative_url }}" alt="De homepage van draf.run met de tekst Your run stays yours">
    <figcaption>De homepage van draf.run</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/geboorte-van-draf/website-install.png' | relative_url }}" alt="De pagina Install Draf op draf.run met uitleg over het installeren van de APK">
    <figcaption>De uitleg om de APK te installeren</figcaption>
  </figure>
</div>


<p style="border: 1px solid #6cb6ff; border-left-width: 6px; border-radius: 4px; padding: 15px 20px; font-size: 1.2em"><strong>Probeer het zelf zonder account of persoonlijke gegevens te delen: <a href="https://draf.run">draf.run</a></strong></p>