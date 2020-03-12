# Functionaliteiten #

Deze pagina bevat een overzicht met de belangrijkste functionaliteiten van Scenariobrowser. 

## Scenario's zoeken ##
* Scenario's zijn gekoppeld aan een of meer routedelen. Door een routedeel op de kaart aan te klikken, wordt een overzicht getoond van de scenario's die beschikbaar zijn voor verkeersproblemen op of afsluitingen van het betreffende routedeel.
* Routedelen kunnen worden gezocht op basis van wegnummer en hectometrering. Als hectometrering en wegnummer bekend zijn, kan aan de hand hiervan via de zoekfunctie snel het bijbehorende routedeel worden teruggevonden. Men hoeft dan niet op de kaart te schuiven totdat de juiste hectometrering is gevonden.
* Uitfilteren scenario's voor wegwerkzaamheden en evenementen. Voor een wegverkeersleider zijn deze twee categorieën vaak niet relevant. Deze kunnen daarom op de kaart uitgefilterd worden, waardoor meteen duidelijk is voor welke routedelen scenario's beschikbaar zijn voor incidenten en files.
* Scenario's kunnen vrij worden ingedeeld in een mappenstructuur. Hiermee kunnen scenario's ook logisch worden gerangschikt en teruggezocht worden.
* Via de zoekfunctie kunnen scenario's ook op (een deel van de) naam worden gezocht of op hun unieke ID wanneer dit bij de gebruiker bekend is. Dit is een waardevolle functie bij mondeling contact, waarbij de ander hetzelfde scenario snel kan openen. De zoekfunctie zoekt gelijktijdig in scenarionamen, namen van routedelen en hectometerposities.

## Scenario's ##
* Scenario's kunnen bestaan uit één of meerdere schakelingen. Hierdoor staat het de eindgebruiker vrij om zo dicht mogelijk in de buurt te komen van een scenarioboekje, of om er voor te kiezen een scenario met meerdere subregels te maken om zo dicht mogelijk in de buurt te komen van een implementatie in een netwerkmanagementsysteem.
* Iedere schakeling van een scenario wordt weergegeven als een kaart met daaronder de DRIP-afbeeldingen die onderdeel zijn van de schakeling, eventueel nog aangevuld met vrij op te geven tekst. 
* Scenario's kunnen worden gekoppeld aan nul of meer stremmingsroutedelen. Deze stremmingsroutedelen worden automatisch in rood weergegeven in ieder kaartje van de schakelingen in het scenario.
* Per schakeling kunnen omleidingsroutedelen worden gekoppeld. Deze worden in groen weergegeven in het kaartje van de schakeling.
* DRIPs worden eveneens weergegeven in het kaartje van de schakeling. Door bovendien op een DRIP in het kaartje te klikken, wordt de ingestelde afbeelding weergegeven. Zo kan een gebruiker snel zien wat op een bepaalde DRIP komt te staan, zonder eerst de naam te hoeven aflezen op de kaart om deze vervolgens weer in de DRIP-afbeeldingen er onder op te zoeken.
* Een scenario bevat ook algemene informatie over het scenario. Zo wordt informatie over de beherende organisatie automatisch ingevuld op basis van het eigenaarschap van het scenario. Daarnaast kan er voor het scenario als geheel ook vrije tekst worden opgegeven die in het scenario wordt weergegeven.
* Er kunnen bestanden als bijlage aan een scenario worden toegevoegd.
* Uitgangspunt is dat scenario's publieke informatie zijn die eenvoudig en vrij gedeeld mogen worden. Derde partijen (denk aan aannemers, evenementorganisatoren, etc.) kunnen zonder account scenario's inzien.
* Alle DRIP-afbeeldingen van een scenario kunnen als zip-bestand worden gedownload, bijvoorbeeld voor implementatie in een netwerkmanagementsysteem.

## Scenario's beheren ##
* DRIP-afbeeldingen worden ontworpen via een API-integratie van de WebDRIP Designer (wdd.s200.nl).
* DRIP-afbeeldingen kunnen ook worden geüpload. Als de bestandsnaam van de afbeelding overeen komt met een DRIP-naam, wordt deze automatisch herkend en gekoppeld. Komt de bestandsnaam niet overeen, dan kan na het uploaden handmatig de juiste DRIP worden gekoppeld.
* Scenario's kunnen worden gearchiveerd als deze niet (meer) gebruikt moeten worden. Gearchiveerde scenario's zijn niet via de kaart vindbaar, om het voor wegverkeersleiders niet onnodig onoverzichtelijk te maken. Nieuwe scenario's zijn daarom standaard gearchiveerd, zodat ze vrijgegeven kunnen worden als ze af zijn.
* Van scenario's wordt versiegeschiedenis bijgehouden. Wanneer een nieuwe versie van een scenario wordt gemaakt, kunnen oude versies nog bekeken worden. Hierdoor is het mogelijk om een nieuwe versie van een scenario te maken, terwijl de oude versie nog actief is in de netwerkmanagementsystemen.
* Er wordt bijgehouden wie een scenarioversie definitief maakt, en wie dus eindverantwoordelijk is voor de betreffende versie.
* Voor bestandsbijlages bij scenario's, kan per bijlage worden aangegeven of dit bestand publiek toegankelijk mag zijn, alleen toegankelijk voor ingelogde gebruikers of alleen voor gebruikers van de eigen organisatie. Standaard geldt de laatste instelling, om niet per ongeluk vertrouwelijke informatie publiek te maken.
* Scenario's kunnen worden gedupliceerd. Dit is handig als een variant op een bestaand scenario gemaakt moet worden (bijvoorbeeld een dicht- en een hindervariant voor een ongeval op een bepaald routedeel). Hierbij kan worden gekozen of omschrijvingen, schakelingen, DRIP-afbeeldingen en/of gekoppelde routedelen wel of niet gekopieerd moeten worden.
* Schakelingen kunnen binnen een scenario worden gekopieerd.
* Scenario's kunnen niet per ongeluk worden verwijderd. Bovendien kan per gebruiker wel of geen rechten worden gegeven om scenario's te kunnen verwijderen. Dit is zo opgezet met de gedachte dat scenario's verwijderen in principe onwenselijk is, omdat het altijd waardevol kan zijn om oude scenario's te hergebruiken.

## Routedelen ##
* Routedelen zijn organisatie-onafhankelijk, aangezien overlappende routedelen ongewenst zijn.
* Routedelen worden eenmalig op de kaart ingetekend. De ingetekende lijnen zijn daarbij kaart-onafhankelijk, dus het is mogelijk om een routedeel in te tekenen voor een toekomstige weg die nog niet op de kaart staat.
* Om overlappende routedelen te voorkomen, is er een functie om routedelen eenvoudig op te knippen. Dit wordt automatisch in bestaande scenario's verwerkt.

## Domeinscheiding ##
* Er is ondersteuning voor domeinscheiding, waardoor meerdere wegbeheerder in dezelfde applicatie kunnen werken.
* Ieder scenario heeft een organisatie als eigenaar. Medewerkers van een organisatie kunnen scenario's van de eigen organisatie definitief maken, verwijderen, etc.
* Medewerkers van andere organisaties kunnen een nieuw concept voorstellen voor een scenario. Hierdoor is het mogelijk om met meerdere organisaties aan een gezamenlijk scenario te werken. De organisatie die wegbeheerder is van het routedeel waarop het scenario van toepassing is behoudt hierbij de eindverantwoordelijkheid over het scenario.
* Organisaties kunnen hun eigen gebruikersaccounts beheren, maar niet die van andere organisaties (met uitzondering van superbeheerders).

## Beheer ##
* Superbeheerder kunnen nieuwe organisaties toevoegen en gebruikersaccounts van alle organisaties beheren.
* Medewerkers van een organisatie kunnen zichzelf registreren voor een account, op basis van het e-mailadres van hun organisatie (het gedeelte na het @). Hierdoor hoeven functioneel beheerders niet alle accounts voor hun collega's aan te maken.
* Functioneel beheerders van hun organisatie kunnen medewerkers van hun organisatie meer rechten geven, bijvoorbeeld de rechten om scenario's te bewerken of om een collega ook functioneel beheerder te maken.
* De locaties van DRIPs worden via een API ingeladen van assets.vcdh.nl. Hierdoor hoeft het beheer hiervan op slechts één locatie gevoerd te worden.

## Algemeen ##
* Er is een context-afhankelijke helpfunctie die uitleg geeft over de verschillende mogelijkheden van de betreffende pagina.
* Gebruikers kunnen zelfstandig hun eigen wachtwoord wijzigen en er is de mogelijkheid om bij een vergeten wachtwoord zelfstandig een nieuwe aan te vragen. Dit ontlast de functioneel beheerders.
* Er kan een overzicht worden verkregen van alle scenario's die van een bepaalde DRIP gebruik maken. Hierbij worden alle afbeeldingen van de DRIP onder elkaar getoond. Dit helpt bij het uniformeren van DRIP-afbeeldingen.
* De weergave van DRIPs en hectometrering op de kaart kan door de gebruiker worden in- en uitgeschakeld. De laatst gebruikte weergave-instelling en positie van de kaart wordt bovendien per gebruiker onthouden.
* Gebruiksvriendelijkheid is een belangrijk ontwerpaspect. Scenariobrowser is gebouwd door een eindgebruiker. Hierdoor is er een logische en makkelijk te gebruiken gebruikersinterface, waarbij onnodige handelingen zo veel mogelijk zijn voorkomen (maar het kan op plaatsen vast nog beter!).