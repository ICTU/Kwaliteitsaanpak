# Processen en voorzieningen

De uitgevoerde BIA heeft betrekking op de hieronder opgenomen processen en voorzieningen.

{Herhaal onderstaande kop en tabel voor elk proces en elke voorziening en vul de naam van het proces/de voorziening in.}

## {proces/voorziening}

| Aspect                    | Beschrijving                                                       |
|:--------------------------|:-------------------------------------------------------------------|
| Eigenaar                  | {De eigenaar van het proces of de voorziening}                     |
| Beschrijving              | {Beschrijving van het proces of de voorziening}                    |
| Gebruikers                | {Gebruikers van het proces of de voorziening}                      |
| Resultaten                | {Belangrijkste resultaten/output van het proces of de voorziening} |
| Relaties/afhankelijkheden | {Relevante interne en externe relaties/afhankelijkheden}           |

# Business impact analyse

Het belang van een proces voor de organisatie wordt beoordeeld aan de hand van de betrouwbaarheidsaspecten vertrouwelijkheid, integriteit en beschikbaarheid, de zogeheten VIB-eisen. Op basis van de mogelijke gevolgen van verlies van deze aspecten worden de benodigde betrouwbaarheidseisen bepaald.

* **Vertrouwelijkheid** betreft de mate waarin de toegang tot en de kennisname van een informatiesysteem en de informatie daarin is beperkt tot een gedefinieerde groep van gerechtigden. De BIA inventariseert de gevoeligheid van het proces voor ongeautoriseerde kennisname.

* **Integriteit** betreft de juistheid en volledigheid van informatie en de bescherming ervan tegen ongeautoriseerde of onbedoelde wijzigingen en vernietiging. De BIA inventariseert de gevoeligheid van het proces voor verminking van gegevens, ongeacht of dit door (software)fouten of moedwillig handelen komt.

* **Beschikbaarheid** betreft de mate waarin een voorziening beschikbaar en toegankelijk is op het moment dat het voor het proces noodzakelijk is. De BIA inventariseert de gevoeligheid van het proces voor uitval van de voorziening en de gevolgen hiervan.

Per proces is onderzocht welke gevolgen een aantasting van de vertrouwelijkheid, integriteit of beschikbaarheid van de bijbehorende informatie en voorzieningen heeft voor de uitvoering van het proces.

Bij het bepalen van de impact zijn de onderstaande impactcategorieën en mogelijke gevolgen in beschouwing genomen.

| Impactcategorie       | Mogelijke gevolgen                                                  |
|:----------------------|:--------------------------------------------------------------------|
| Financieel            | Financiële gevolgen voor het budget                                 |
|                       | Verlies van waardevolle middelen                                    |
|                       | Boetes en juridische aansprakelijkheid                              |
|                       | {verdere financiële gevolgen}                                       |
| Bestuurlijk/politiek  | Organisatie/proces onder druk                                       |
|                       | Beschadiging van de reputatie                                       |
|                       | {verdere bestuurlijke/politieke gevolgen}                           |
| Operationeel          | Verlies van managementcontrole/-stuurkracht                         |
|                       | Verminderd vermogen om veranderingen door te voeren                 |
|                       | Verminderd vermogen om nieuwe producten en diensten te introduceren |
|                       | Overtreding van wet- en regelgeving of normen                       |
|                       | {verdere operationele gevolgen}                                     |
| Burgergerelateerd     | Getroffen burgers                                                   |
|                       | Verlies van vertrouwen of goodwill                                  |
|                       | {verdere burgergerelateerde gevolgen}                               |
| Medewerkergerelateerd | Verminderde motivatie/productiviteit medewerkers                    |
|                       | {verdere medewerkergerelateerde gevolgen}                           |

## Impactscore

Tijdens de BIA voor {proces/voorziening} is de impact van een aantasting van de drie betrouwbaarheidsaspecten beoordeeld. De resultaten van deze beoordeling zijn als volgt.

| Impact            | Zeer hoog (A) | Hoog (B) | Middel (C) | Licht (D) | Verwaarloosbaar (E) |
| :-----------------| :-----------: | :------: | :--------: | :-------: | :-----------------: |
| Vertrouwelijkheid |               |          |    {X}     |           |                     |
| Integriteit       |               |   {X}    |            |           |                     |

| Impact            | 1 uur | 1 dag | 2-3 dagen | 1 week | 1 maand |
| :-----------------| :---: | :---: | :-------: | :----: | :-----: |
| Beschikbaarheid   |  {X}  |       |           |        |         |

### Vertrouwelijkheid

{Beschrijf de beoordeelde scenario’s van vertrouwelijkheidsverlies/-aantasting (inclusief gevolgen) en de onderbouwing van de impactscore.}

### Integriteit

{Beschrijf de beoordeelde scenario’s van integriteitsverlies/-aantasting (inclusief gevolgen) en de onderbouwing van de impactscore.}

### Beschikbaarheid

{Beschrijf de meest invloedrijke onbeschikbaarheidsscenario’s (inclusief gevolgen) en de onderbouwing van de impactscore. Besteed hierbij expliciet aandacht aan de duur van de onbeschikbaarheid. Denk ook aan de maximale duur van een verstoring voordat de gevolgen onaanvaardbaar worden (MTPD, maximum tolerable period of disruption), de beoogde maximale tijd waarbinnen de voorziening of het proces moet zijn hersteld (RTO, recovery time objective) en de beoogde maximaal aanvaardbare hoeveelheid gegevensverlies, uitgedrukt in tijd (RPO, recovery point objective).}

## Conclusie

Uit de classificatiesessie is aan de hand van de BIA gebleken dat de BIO een {onvoldoende/afdoende} beveiligingsniveau biedt voor {proces/voorziening}.

Op basis van de BIA zijn de mogelijke gevolgen van de aantasting van de vertrouwelijkheid, integriteit en beschikbaarheid van {proces/voorziening} bepaald.

Deze resultaten vormen, samen met de toepasselijke eisen uit de BIO en eventuele aanvullende normenkaders, het uitgangspunt voor de verdere risicoanalyse en het bepalen van passende beveiligingsmaatregelen.

{Uitleg waarom}.

{Optioneel: Daarom is besloten om een threat and vulnerability assessment (TVA) uit te voeren in een aparte sessie waarin risico’s ten aanzien van de voorziening geïdentificeerd worden.}
