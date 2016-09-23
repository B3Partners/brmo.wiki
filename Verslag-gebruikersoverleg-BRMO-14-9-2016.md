Aanwezig:
* Heijn Peeters (Provincie Zeeland) 
* Maaike Bos (Provincie Drenthe) 
* Niels van Rijn (Provincie Zuid-Holland) 
* Robin Wevers (Provincie Zuid-Holland)
* Dini Scheffer (Provincie Gelderland)
* Jacques Zeguers (Provincie Limburg)
* Reinier van den Anker (Provincie Overijssel)
* Reinder Hoekstra (Provincie Overijssel)
* Marieke de Jong (Provincie Flevoland)
* Chris van Lith (B3Partners) 

Afwezig:

* Aart Allemekinders (Provincie Zeeland) 
* Edgar Karel (Provincie Zuid-Holland)
* Carel Stortelder (Provincie Gelderland) 
* Harrie van Dijk (Provincie Gelderland)  
* Wim van Deijzen (Provincie Gelderland) 
* Karel van Buul (Provincie Gelderland)
* Corné Hogerheijde (Provincie Drenthe) 
* Wim Wispelweij (Provincie Gelderland) 
* Jan Haasnoot (Provincie Overijssel) 
* Dick Vastenhoud (Wetterskip Fryslan)
* Corné de Zwart (Veiligheidsregio Hollands Midden) 
* Mario van Wanrooij (Veiligheidsregio Limburg-Noord)
* Mark Wolters (Veiligheidsregio Limburg-Noord)

# 1. Opening
Chris opent de vergadering en heet de aanwezigen welkom.

## vaststellen agenda
Agenda wordt ongewijzigd vastgesteld.

## verslag vorig overleg (zie github)
Marieke de Jong (Flevoland) wil graag weten of er inmiddels iets bekend is over de ArcGIS issue (zie github #202). Mark Prins (B3Partners) was/is hiermee bezig. Hij heeft de situatie per database geanalyseerd. Hij denkt dat een SDE schema vereist is in database. Marieke heeft hierover contact gehad met Ordina. Zij geven aan dat dit ook mogelijk is zonder het SDE schema (mits juist ingericht). Nader onderzoek nodig.
Provincie Overijssel heeft B3P opdracht gegeven om de views in P8 in orde te maken (verschillende views worden omgezet  en de (materialized) views worden automatisch ververst. 

Verder zijn er geen andere opmerkingen over het verslag van vorige keer.

# 2. Terugkoppeling analyse BAG-mapping

Robin heeft een aantal slides gemaakt (deze staan op github) en geeft een korte uitleg hierover.  Er zijn 4 registraties in BRMO; Het is belangrijk om te weten waar (uit welke registratie) een object komt in BRMO.  (Hij zal later een overzicht ook voor BRK maken.) Naar zijn mening moet de mapping/analyse in de standaard handleiding opgenomen worden. 

Hij legt de relaties tussen de verschillende tabellen uit.
- Historie en toekomst: deze gegevens worden geparkeerd en niet in de actuele tabellen opgenomen. 
- In onderzoek: wordt niet opgenomen
- Inactieve gegevens worden gemarkeerd (bv. als iets gecorrigeerd moet worden); maar geen synchronisatie fouten.

Er ontstaan problemen bij het maken van een selectie op basis van een vlak: (lijn loopt door een gebouw heen): Er moet dan eerst de objecten/panden met bijbehorende adressen opgezocht worden. Op dit moment moet een selectie/query nog handmatig aangepast worden. In de toekomst worden de meegeleverde views verbeterd.

Robin vertelt dat Provincie ZH geïnteresseerd is in dialoog over dit onderwerp.(je leert van elkaar/ervaring uitwisselen).Geïnteresseerden graag contact opnemen met Robin: 
- Telefoon: 06 4794 2300
- E-mail: r.wevers@pzh.nl

Chris vertelt dat de mapping van alle ondersteunde BR’s is toegevoegd aan GitHub (https://github.com/B3Partners/brmo/wiki/Mapping-basisregistraties) maar een nog gedetailleerde documentatie niet mogelijk is tenzij er extra uren beschikbaar komen. Minder werken aan bugs en meer documentatie schrijven?. B3P wordt door de klanten gestuurd. Robin zal nog het document Mapping van BR’s doorlezen. Misschien is dat het wel wat hij zoekt.

Chris vraagt of er mensen zijn die interesse hebben in een PDF vorm van handleiding.  Of is de wiki voldoende? Documentatie wordt wel steeds uitgebreider waardoor het zoeken moeilijker wordt. 
Chris zal de handleiding aanpassen, veel eruit halen, en een reeks links toevoegen waardoor deze handleiding stabieler wordt. Issues terugzoeken gaat ook niet makkelijk. Gebruikers die op zoek zijn naar bepaalde issues (of willen weten of bepaalde issues al aangemaakt zijn) kunnen beter een e-mail sturen naar support@b3partners.nl.

# 3. Controle ontvangen berichten (zeker stellen dat alles ontvangen is)

# 4. Behoefte aan BRP - informatie

# 5. Update naar Java8

# 6. Voortgang/Aandachtspunten implementatie

# 7. Rondvraag

# 8. Sluiting
