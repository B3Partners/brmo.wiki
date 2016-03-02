Aanwezig:
* Hein Peters (Provincie Zeeland)
* Aart Allemekinders (Provincie Zeeland)
* Maaike Bos (Provincie Drenthe)
* Marco Soetens (Provincie Zuid-Holland)
* Niels van Rijn (Provincie Zuid-Holland)
* Robin Wevers (Provincie Zuid-Holland)
* Carel Stortelder (Provincie Gelderland)
* Marieke de Jong (Provincie Flevoland)
* Harrie van Dijk (Provincie Gelderland)
* Wim van Deijzen (Provincie Gelderland)
* Dick Vastenhoud (Watterskip Fryslan)
* Reinier van den Anker (Provincie Overijssel)
* Chris van Lith (B3Partners)

Afwezig:
* Corné Hogerheijde (Provincie Drenthe)
* Hans Pettinga (Provincie Drenthe)
* Wim Wispelweij (Provincie Gelderland)
* Jan Haasnoot (Provincie Overijssel)
* Corné de Zwart (Veiligheidsregio Hollands Midden)
* Veiligheidsregio Utrecht

#1 Opening
Chris opent vergadering om 10:30u, Robin Wevers, nieuw vanuit Zuid-Holland, introduceert zich: meegewerkt aan totstandkoming van de BAG.

##1a vaststellen agenda
De agenda wordt ongewijzigd vastgesteld.

##1b verslag vorig overleg (zie Github)
Punt 4 moet gecorrigeerd worden. Wetterskip Fryslân gebruikt de SOAP service voor schouwen (en niet voor belastingzaken)

#2 Kwaliteit van de data
##2a BRK  
* Data van Gelderland is opgeleverd en ingeladen bij B3P. Er zijn afwijkingen geconstateerd (dubbele berichten). Daarom is door b3p een Rapport opgesteld. Er waren ook eigendomsproblemen maar dit is inmiddels grotendeels opgelost.
Gelderland heeft een testbestand aangevraagd bij Kadaster (van een klein gebied) om de berichten te kunnen controleren. Wim meldt dat er nog geen vebeteringen zijn en dat klopt omdat de nieuwe dump nog niet is ingelezen. Chris raadt aan de opnieuw getransformeerde dump bij Gelderland in te lezen; deze is al beschikbaar in Gelderland.
* Initiële stand Flevoland was niet in orde, bij Kadaster klopt het al niet: gaten in stand. Voor Flevoland wordt ook een Rapport (analyse) opgesteld. Opmerking Marieke: waarom vindt B3P het inladen van een nieuwe stand uiterste optie? Eerst moet je weten wat er precies aan de hand is:  
– berichten fixen  
– eigendomsrechten (was fout in code, is inmiddels gefixed)  
– en volgorde berichten (mogelijk verwijderberichten gemist in het verleden)  
* BRK heeft ook geen volgnummers van berichten, daarom weet je helaas niet of je een bericht mist.
* B3P heeft geometrie query's opgesteld; hierdoor is gebleken dat er gaten in de data zijn en percelen centimeters afwijken. Snippers van centimeters. Is Kadaster daar wel van op de hoogte? Formeel zou dit aan Kadaster gemeld moeten worden.  

Is er een Gebruikersraad Kadaster met vertegenwoordiger van provincies? Peter vd Zaan (PZH) was vertegenwoordiger maar raad is opgeheven. Provincies gaan punten verzamelen – na analyse door B3P – doorspelen naar contactpersoon BRK van de  Content werk groep. Chris overlegt met Carel en Reinier en koppelt terug via de mailinglijst.  



##2b BAG
###mapping
###meerdere gebruiksdoelen
###actualiteitvan gemeente, buurt, wijk en woonplaats
###filter van BAG objecten op status, geldigheid e.a.
###woonplaats vanuit openbare ruimte of nummeraanduiding
###inactieve records meenemen of niet
###VBO zonder PAND
###in onderzoek
###authentiek vs comfort
###terugmeldfaciliteit
#3 Snelheid/betrouwbaarheid van verwerking berichten
##3a Stand
##3b Mutaties
#4 Voortgang/aandachtspunten implementatie
##4a Bugfixes
##4b Bugs open
##4c Verbeteringen
#5 Allerlei
##5a beheer via commandline
##5b RSGB 3.0
##5c NHR
##5d BGT
#6 WVTTK
#7 Sluiting