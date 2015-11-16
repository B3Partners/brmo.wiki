Aanwezig:
* Jannie Groenendal, Provincie Gelderland
* Wim Wispelweij, Provincie Gelderland
* Carel Stortelder, Provincie Gelderland
* Hein Peters, Provincie Zeeland
* Dick Vastenhoud, Wetterskip Fryslan
* Ben Krabbendam, Veiligheidsregio Utrecht
* Eelco Herlé
* Chris van Lith, B3Partners 

Acties verslag zijn gerealiseerd, er zijn geen  acties nav verslag

Afgesproken is dat Chris iedereen op de hoogte houdt via een mailing lijst, aan de deelnemers van het overleg wordt gevraagd  aan te geven als er extra adressen moeten worden opgenomen in de ze lijst.

Github:
* https:/Github.com/b3partners/brmo
* https:/Github.com/b3partners/brmo/wiki

Op de wiki staan alle handleidingen, ook de views en de beschrijving daarvan staan op de githup
Welke tabellen gevuld zijn en waarmee, bijzonderheden
Zelf op wiki plaatsen kan, evt info naar b3p sturen dan zetten zij het op GitHub

Met name BAG, veiligheidsregio, raadplegend

Geo magazijn waar BAG extract wordt ingelezen.
Op zoek naar hoe kan ik de afdelingen verder faciliteren, welke gegevensverzamelingen zijn interessant irt veiligheidstaken.
Hoe order je de gegevens en hoe maak je zaken inzichtelijk voor de gebruikers.
Met name dynamische gegevens

Postgres 9.1. ondersteunt geen materialized views, deze moet ivm Esri deze ondersteund nog geen Postgres 9.3

Voor Oracle worden de views zoveel mogelijk  gelijk getrokken

Voor Wetterskip bijvoorbeeld wel 9.3 dan wel materialized views

Gelderland en Overijssel zijn behoorlijk ver met het laden van BRK en GAB in de BRMO.
Deze week de laatste tetst en controles.

Flevoland gaat over van Postgress(door B3P gehost)  naar Oracle (In huis).
Provincie Gelderland, Zeeland en Flevoland hebben een groot aantal views op de BRMO gedefinieerd. Samen documenteren ze deze views. Doel van de views is om te voorzien in de informatiebehoefte vanuit (nu nog) vooral de WK-afdelingen.

Uitnodiging vanuit het ‘ view-overleg’  om deel te nemen vanuit ‘ BRMO-provicnies’ 
Het kan voor medewerkers GEO-informatievoorziening en DBA’s interessant zijn om hieraan deel te nemen. Zo leert men de views (en vooral de daar achterliggende informatiebehoeftes en analyses) kennen. Tevens worden er zaken besproken zoals het aansluiten van de B3P-frontend en de ESRI-frontend op het RSGB-model (dus de presentatie van de gegevens vanuit de BRMO aan de organisatie)

Door het ‘ view-team’ zijn services gemaakt ter ontsluiting van de BRK met de BRMO naar vastgoedsystemen. In zeeland, Noord Holland en Gelderland heeft men het systeem ‘P8’ van Ireal.
In december wordt RSGB 3.0 door KING aangenomen als de nieuwe versie-standaard.
B3P zal daarna migratie van 2.2 naar 3.0 gaan programmeren. Exacte oplevermoment in afstemming met de provincies en binnen de grensen van het redelijk haalbare voor het ontwikkelteam binnen B3P.


Metadata is onafhankelijk van platform

B3P zal in structuur indien noodzakelijk per platform onderscheid maken

Wetterskip nu via GEOweb, willen geen black box en daarom nu B3P, nu niet met SKP omdat inrichting SKP m.b.t. beheer en onderhoud niet in te passen is.
NHR en BRP wel gewenst en nog niet mee gestart

Vraag wie al NHR?

Zeeland BRMO laatste versie, SKP mutaties lopen,  locatie specifieke gegevens in Tomcat update gaat nu heel simpel. Woensdag gaan de mutaties lopen

Views

Schema van Wetterskip en aanvraag / offerte van Chris wordt gedeeld.

Beveiliging persoonsgegevens: mail doorgestuurd naar Chris

RSGB3
* Plaat toegelicht
* Vergelijking RSGB  3.0 en 2.2
* Kruisje is RSGB 3 gelijk aan RSGB 2.2
* Weg zijn over algemeen vereenvoudigingen
* Wel zakelijk recht toe te voegen, echter aantekeningen gaan er bij de gemeentes uit, onderling beslissing over nemen
* Landinrichting nu wel echter wordt niet mee geleverd door BRK
* Model is beter voorbereid op BRK/ NHR/BAG/ BGT / WOZ/ persoonsgegevens BRP zit er niet in
* Hulptabellen voor Provincies en waterschappen worden geleverd door B3P geeft Chris aan.
* Tabel wordt op GitHub gezet Vergelijking RSGB2.2.   3.0
* RSGB3.0 opgezet als metadatamodel, met primarikeys, daardoor eenvoudiger te verwerken.
* Goedkeuring in sept en vaststelling in dec

Rondvraag
NHR start met HR vraagservice
Digilevering in dec- jan

Wetterskip:steeds meer afnemers kan de beloofde service worden gehaald m.b.t. support?

Chris geeft aan dat extra medewerker is aangesteld en dat support beter bemand
