---
layout: post
title: "Draf: the privacy-first run tracking app"
date: 2026-12-25
tags: [running, ai, privacy, claude]
description: "Waarom ik in de kerstvakantie Draf bouwde, een privacy-first hardloopapp."
---

Kerstvakantie, een takenlijst voor werk waar nog best wat op staat, maar ik kies ervoor om dit deels naast mij neer te leggen en aan iets te werken waar ik zelf tijd in wil steken. En vanuit de behoefte om iets te leren ontstond de behoefte om iets te maken. Echte projecten werken het beste ...

## Waarom niet mijn eigen Strava?

Ik hou van hardlopen en maak hiervoor gebruik van verschillende platformen. Polar: vanwege mijn smartwatch, Strava: want dat was de eerste en bevat dus nu mijn volledige hardloophistorie (er is iets met hardlopers en statistieken...). Verder gebruik ik geen sociale functies van Strava. Ik volg niemand, geef niets om segmenten of leaderboards en zit ook niet te wachten op kudos van vreemden. 

## Wat is het grootste pijnpunt van Strava?

Dit is geen aanklacht tegen Strava. Strava is geweldig, ik was meteen fan van de eenvoud, het platform is door alle jaren heen vrijwel foutloos (onlangs ervoer ik pas de eerste echte bug), en zelfs voor cheapskates zoals ik die op het Free-abonnement blijven, biedt Strava voldoende functies. 

Met alle AI-coding power die we nu hebben, wilde ik aanvankelijk mijn eigen Strava realiseren als [leerproject]({{ "/2026/12/25/draf-maken-met-ai/" | relative_url }}), maar gaandeweg realiseerde ik mij dat ik misschien wel het grootste pijnpunt van Strava zou kunnen aanpakken. 

Het probleem met platformen als Strava en Polar is dat ze gigantisch veel data verzamelen. In deze tijd van AI-hacks is dat een goudmijn, en dat heeft Strava ook eerder [in verlegenheid gebracht](https://techcrunch.com/2018/01/28/strava-exposes-military-bases/). Het verbaast mij telkens hoeveel mensen alles open en bloot op Strava plaatsen, soms zelfs zonder dat ze het doorhebben. Thuisadressen, tijdstippen waarop je gaat sporten: het is voor iedereen te zien als je het niet goed afschermt. 

De naïviteit die ik ook als Software Engineer had in het verleden t.a.v. data verzamelen en het gebrek aan ethiek in ons vakgebied herkende ik ook in het verhaal dat Felienne Hermans (lees haar [nieuwsbrief](https://www.felienne.nl/)) deelde in de [podcast van NRC Het Uur](https://podcasts.apple.com/nl/podcast/felienne-hermans-de-geest-van-ai-kan-nog-terug-in/id1643003287?i=1000806948340). We denken te weinig na over de consequenties van al die keuzes voor anderen.

## Let's name it: Draf

Tja, naming things, ook een leuk onderdeel van een nieuw project waar je energie van kan krijgen, dus ik ging op zoek naar een leuke naam. Al snel ging ik op zoek naar vertalingen van "hardlopen" in andere talen. In het Afrikaans wordt het woord draf gebruikt en dit woord vond ik het leukste: lekker kort, in West-Brabant is "d'raf" liggen, ook iets wat mij overkomt na een hardloopwedstrijd. Ik vond Draf dus kort, grappig, en [Draf.run](https://draf.run) was ook nog vrij.

## ... en Draf?

Ik zal niet zeggen dat Draf het niveau van en feature parity met Polar en Strava heeft. Hartslaganalyse, running index en hardwareondersteuning zitten er voorlopig nog niet in. Voorlopig werkt het ook alleen op Android, en alleen via een APK. De Google Play Store verwacht dat je veel bètatesters meeneemt voor je [publiek wordt toegelaten](https://support.google.com/googleplay/android-developer/answer/14151465): ongetwijfeld heeft dit met de hoeveelheid AI-gegenereerde apps te maken.

### Wat Draf wel heeft

* Tracken en inzien van je runs, ook op de kaart (met dank aan [OpenStreetMap](https://www.openstreetmap.org/))
* Backup & restore maken van je runhistorie (encrypted)
* Delen van een (geanonimiseerde) run via een tijdelijke link
* Een website met informatie over hoe je een APK installeert 
* Een [open-source codebase](https://github.com/dev-marc/draf) en je bent vrij om mee te testen en issues aan te dragen

<p style="border: 1px solid #6cb6ff; border-left-width: 6px; border-radius: 4px; padding: 15px 20px; font-size: 1.2em"><strong>Probeer het zelf zonder account of persoonlijke gegevens te delen: <a href="https://draf.run">draf.run</a></strong></p>

<div class="image-row">
  <figure style="flex-basis: 200px">
    <img src="{{ '/assets/images/geboorte-van-draf/app-activity.webp' | relative_url }}" alt="Het activiteitenscherm van de Draf-app: een run van 22,09 km met tijd, tempo en de route op de kaart">
    <figcaption>Een run in de Draf-app</figcaption>
  </figure>
  <figure style="flex-basis: 200px">
    <img src="{{ '/assets/images/geboorte-van-draf/website-home.png' | relative_url }}" alt="De homepage van draf.run met de tekst Your run stays yours">
    <figcaption>De homepage van draf.run</figcaption>
  </figure>
  <figure style="flex-basis: 200px">
    <img src="{{ '/assets/images/geboorte-van-draf/website-install.png' | relative_url }}" alt="De pagina Install Draf op draf.run met uitleg over het installeren van de APK">
    <figcaption>De uitleg om de APK te installeren</figcaption>
  </figure>
</div>
