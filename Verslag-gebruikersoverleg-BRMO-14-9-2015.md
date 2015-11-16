Aanwezig:
- Chris van Lith, B3Partners 
- Jannie Groenendaal, Provincie Gelderland
- Wim Wispelweij, Provincie Gelderland
- Carel Stortelder, Provincie Gelderland
- Hein Peters, Provincie Zeeland
- Dick Vastenhoud, Wetterskip Fryslân 
- Ben Krabbendam, Veiligheidsregio Utrecht 
- Eelco Herlé, Provincie Drenthe

Acties verslag zijn gerealiseerd, er zijn geen acties n.a.v. verslag

Afgesproken is dat Chris iedereen op de hoogte houdt via een mailing lijst, aan de deelnemers van het overleg wordt gevraagd aan te geven als er extra adressen moeten worden opgenomen in deze lijst.

* GitHub, adres: 
    - https:/Github.com/b3partners/brmo
    - https:/Github.com/b3partners/brmo/wiki

* Op de wiki staan alle handleidingen en ook de views en de beschrijving daarvan staan op de GitHub
* Ook is er een document waarop is aangegeven welke tabellen gevuld zijn en waarmee, inclusief de bijzonderheden
* Zelf op wiki plaatsen kan, echter het is ook mogelijk de informatie naar B3-Partners sturen dan zetten zij het op GitHub
* De Veiligheidsregio, werkt met de BAG vooral raadplegend er is een Geo magazijn waar het BAG extract wordt ingelezen.

    - Op zoek naar hoe kan ik de afdelingen verder faciliteren, welke gegevensverzamelingen zijn interessant irt. veiligheidstaken.
    - Hoe order je de gegevens en hoe maak je zaken inzichtelijk voor de gebruikers.
    - Met name dynamische gegevens

* Postgres 9.1. wordt gebruikt bij de provincies die ESRI gebruiken, helaas ondersteunt deze versie geen materialized views. Esri  ondersteund nog geen Postgres 9.3, de versie die deze views wel ondersteund.
* Voor Oracle worden de views zoveel mogelijk  gelijk getrokken
* Wetterskip maakt wel wel gebruik van Postgress 9.3 en kan wel materialized views gebruiken
* Gelderland is behoorlijk ver met het laden van BRK en BAG in de BRMO. Deze week worden de laatste testten en controles uitgevoerd m.b.t. de BRK-mutaties, daarna start de verwerking van de BAG Mutaties.
* Flevoland gaat over van Postgres(door B3 gehost)  naar Oracle (In huis).
* Provincie Gelderland, Zeeland en Flevoland hebben een groot aantal views op de BRMO gedefinieerd. Samen documenteren ze deze views.
* Doel van de views is om te voorzien in de informatiebehoefte vanuit (nu nog) vooral de WK-afdelingen en de DLG (P8)
* Maandag 7 september heeft er een view-overleg plaatsgevonden. Het kan voor medewerkers GEO-informatievoorziening en DBA’s interessant zijn om hieraan deel te nemen. Zo leert men de views (en vooral de daar achterliggende informatiebehoeftes en analyses kennen. Tevens worden er zaken besproken zoals het aansluiten van de B3-front-end en de ESRI-front-end op het RSGB-model (dus de presentatie van de gegevens vanuit de BRMO aan de organisatie). Als er een volgen view overleg wordt gehouden zal de uitnodiging ook naar de deelnemers van het BRMO-overleg worden gestuurd.
* Door het ‘ view-team’ zijn services gemaakt ter ontsluiting van de BRK met de BRMO naar oa het vastgoed systeem P8 en t.b.v. ArcGis
In oa. Zeeland, Overijssel, Noord Holland en Gelderland gebruikt men voor de bezitsregistratie (DLG) het systeem ‘P8’ van I-Real.
In december wordt RSGB 3.0 door KING aangenomen als de nieuwe versie-standaard.
* B3Partners zal daarna migratie van 2.2 naar 3.0 gaan realiseren. Het exacte oplevermoment zal in afstemming met de provincies / afnemers  en binnen de grenzen van het redelijk haalbare voor het ontwikkelteam binnen B3-partners worden bepaald.


De metadata is platform onafhankelijk

B3P zal in structuur indien noodzakelijk per platform onderscheid maken

Wetterskip nu via GEOweb, willen geen black box en daarom nu B3-Partners, nu niet met SKP omdat inrichting SKP m.b.t. beheer en onderhoud niet in te passen is. NHR en BRP wel gewenst en nog niet mee gestart


Zeeland heeft de laatste versie van de BRMO geinstalleerd, de standlevering is ingelezen, de  verwerking van locatie specifieke gegevens in TomCat update gaat nu heel simpel . Woensdag gaan de mutaties lopen


**Views**

Schema van Wetterskip en de aanvraag  en de  offerte t.b.v Wetterskip wordt gedeeld.

Beveiliging persoonsgegevens: Zie bijlage 1 

**RSGB3**

Plaat toegelicht
Er is een excel met daarin de vergelijking RSGB  3.0 en 2.2:
* er staat een kruisje als de RSGB 3 gelijk is aan RSGB 2.2
* Weg zijn over algemeen vereenvoudigingen
* Wel zakelijk recht toe te voegen, echter aantekeningen gaan er bij de gemeentes uit, onderling beslissing over nemen
* Landinrichting nu wel echter wordt niet mee geleverd door BRK
* Model is beter voorbereid op BRK/ NHR/BAG/ BGT / WOZ/ persoonsgegevens BRP zit er niet in
* Hulptabellen voor Provincies en waterschappen worden geleverd door B3P geeft Chris aan.

De tabel wordt op GitHub gezet “Vergelijking RSGB 2.2. met  3.0”

RSGB3.0 opgezet als metadatamodel, met primary keys, daardoor eenvoudiger te verwerken.

**Rondvraag**

NHR -> Drenthe start met HR vraagservice, Digilevering in dec- jan

Wetterskip -> steeds meer afnemers kan de beloofde service worden gehaald m.b.t. support? Chris geeft aan dat extra medewerker is aangesteld en dat support beter bemenst is.



# Bijlage 1
## Notitie Gelderland:
Deze notitie is opgesteld omdat de provincie beschikt over een kopie van de Kadastergegevens die betrekking hebben op Gelderse percelen. De Nederlandse overheid heeft bepaald dat iedereen openbare overheidsgegevens (open data) mag gebruiken en verspreiden. Echeter de gegevens uit de Basisregistratie Kadaster (BRK) en de openbare registers worden door het Kadaster niet als open data aangeboden. Zie website Kadaster: http://www.kadaster.nl/web/Themas/Open-data/Het-Kadaster-en-open-data.htm

De provincie heeft per april 2015 een contract afgesloten met het Kadaster voor de zogenaamde “BRK Levering”,  een digitaal bestand met actuele informatie over percelen en rechthebbenden uit de Basisregistratie Kadaster (BRK).

Bij deze bepaling is opgenomen de regel:
Ondergetekende is bekend met het feit dat de gevraagde informatie alleen gebruikt mag worden voor de uitoefening van een openbare (wettelijke) taak.

In een verdere toelichting staat het volgende:
In de informatie die u van het Kadaster ontvangt, komen persoonsgegevens voor. Deze gegevens kunnen leiden tot identificatie van een persoon. Het gaat dan bijvoorbeeld om een naam of huisadres. Het Kadaster mag persoonsgegevens leveren, omdat dit noodzakelijk is voor een goede uitvoering van onze publieke en wettelijke taak. U mag de ontvangen informatie inclusief de persoonsgegevens verder verwerken, maar dat mag alleen als u de persoonsgegevens gebruikt voor dezelfde doeleinden als waarvoor het Kadaster ze heeft geregistreerd. De persoonsinformatie mag bijvoorbeeld niet voor marketingdoeleinden worden gebruikt.

Inzage in de (vertrouwelijke) gegevens via applicaties is middels rollen te beperken tot bevoegde personen (bijvoorbeeld in het systeem voor bezitsregistraties). Daarnaast zijn deze gegevens zijn ook beschikbaar voor GEO-applicaties (bijvoorbeeld ArcGIS) middels views en/of services. Voor dit doel worden de services opgedeeld in:
services met alleen openbare data
services met openbare data en vetrouwelijke data


**Samenvattend**
Informatie uit de BRK is geen open data. Daarnaast bevat de BRK persoonsgegevens die beperkt gebruikt mogen worden. Daarom geldt het principe “doelbinding” waarbij het gebruik van BRK gegevens alleen verwerkt mag worden indien er sprake is van gebruik in het kader van een publieke of wettelijke taak. Om die reden is gautoriseerd en beveiligd gebruik van deze gegevens noodzakelijk.  