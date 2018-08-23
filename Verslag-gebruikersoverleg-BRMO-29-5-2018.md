Aanwezig:


    * Reinier van den Anker (Provincie Overijssel)
    * Margot Quist (Gemeente Gouda)
    * Dick Vastenhoud (Wetterskip Fryslan)
    * Mark Wolters (Veiligheidsregio Limburg-Noord)
    * Hein Peeters (Provincie Zeeland)
    * Chris van Lith (B3Partners)
    * Jos Koper (B3Partners)
    * Kees-Jan Lammers (B3Partners)
    * Carel Stortelder (Provincie Gelderland)
    * Maaike Bos (Provincie Drenthe)
    * Aart Allemekinders (Provincie Zeeland)
    * Rinny van der Meulen (Provincie Overijssel)
    * Karel van Buul (Provincie Gelderland)
    * Reinder Hoekstra (Provincie Overijssel)
    * Youri Soemers (Provincie Limburg)
    * Clémence Janssen-Verjans (Provincie Limburg)
    * Martjan Hendriks (Provincie Gelderland)
    * René Wassink (Provincie Gelderland)
    * Jeroen Rijkse (Gemeente Gouda)
    * Boudewijn de Hoop (Omgevingsdienst Rivierenland)
    * Arne Peters (Gemeente Tynaarlo)
    * Ed van der Linden (Gemeente Vlaardingen)
    * Herbert van Hulten (Gemeente Vlaardingen)
    * Dennis Flikweert (Gemeente Goeree-Overflakkee)
    * Johan Pruim (Provincie Flevoland)
    * Guust Vriends (Provincie Noord-Brabant)
    * Marco van Antwerpen (Provincie Zeeland)
    * Jos Backus (Waterschap De Dommel)
    * Dianne van Eijndhoven (Waterschap De Dommel)
    * Ali Raziei (Provincie Noord-Brabant)

Afwezig:

      
    * Wim Kosten (Provincie Zeeland)
    * Edwin van Vugt (Waterschap De Dommel)
    * Stef Erftemeijer (Gemeente Maassluis)
    * Maarten Berkhout (Gemeente Midden-Delfland)
    * Corné Hogerheijde (Provincie Drenthe)
    * Marieke de Jong (Provincie Flevoland)
    * Jan Haasnoot (Provincie Overijssel)
    * Jacques Zeguers (Provincie Limburg)
    * Mario van Wanrooij (Veiligheidsregio Limburg-Noord)
 
# 1. Opening

Chris opent de vergadering en heet de aanwezigen welkom. De opkomst is groot, waarschijnlijk vanwege de combinatie BRMO/Flamingo onderwerpen.

# a. vaststellen agenda

De agenda wordt vastgesteld met toevoeging van het onderwerp “is er interesse om buiten een GIS viewer via zoeksleutel informatie te krijgen uit BRMO?”. Dit agendapunt heeft Waterschap De Dommel voorbereid  en wordt besproken bij  Rondvraag (punt 7).

# b. verslag vorig overleg

Het verslag (zie wiki) wordt goedgekeurd.

Actie B3Partners: graag een notificatie sturen wanneer een verslag geplaatst is op wiki. 


# 2. Toelichting op wijzigingen BRMO/Kadaster (per juli 2018)

Kadaster is in de fase vernieuwingen. Kadaster heeft de volgende lijst gestuurd:

1. Natuurlijke Personen (NP)
   * Voor natuurlijke personen die geen koppeling met de Basisregistratie Personen (BRP) hebben gaan wij u alle mutaties leveren van de persoonsinformatie. Ook als er geen wijziging in de BRK aan ten grondslag ligt. Deze informatie kunt u alleen van het Kadaster ontvangen en is belangrijk voor de juiste belastingoplegging en andere processen waarvoor u BRK Levering gebruikt. 
   * Van natuurlijke personen die wel een koppeling met de BRP hebben leveren wij bij iedere mutatie van het object de meest actuele informatie. Wijzigingen in de persoonsinformatie zoals een verhuizing of overlijden leveren wij niet. Voor gekoppelde personen kunt u deze informatie uit de BRP te halen.
2. Niet-Natuurlijke Personen (NNP)
    * Als in de BRK de naam, zetel of rechtsvorm door middel van een ingeschreven akte wordt aangepast ontvangt u hier een mutatiebericht van. 
    * Voor NNP’s die geen koppeling met het Handelsregister hebben sturen wij u ook wijzigingen in het bedrijfsadres. 
    * Voor NNP’s die wel een koppeling met het Handelsregister kunt u de meest actuele situatie ophalen bij het Handelsregister.
3. Adressen
Alle wijzigingen in adressen krijgt u na deze aanpassing van ons als mutatie. U beschikt hiermee altijd over actuele adresinformatie van de kadastrale objecten waarop u geabonneerd bent.
4. Aantal mutaties
Door deze aanpassingen leveren wij meer mutaties. Om de levertijd te kunnen blijven waarborgen zal het maximale aantal mutaties dat wij dagelijks leveren verhoogd worden van 30.000 naar 50.000 mutaties.
5. elke individuele afgifte kent nu ook een “klantAfgiftenummer” en (indien van toepassing) een “contractAfgiftenummer” 
6. aan het verzoekbericht is het selectiecriterium “klantAfgiftenummer” toegevoegd. 
7. het antwoordbericht is uitgebreid met: het klantAfgiftenummer per afgifte, (indien van toepassing) het contractAfgiftenummer per afgifte, het aantal in het bericht geleverde afgiftes en het hoogst beschikbare klantAfgiftenummer 
8. de bestandsgegevens zijn uitgebreid met o.a. de waarde van de checksum volgens digikoppeling standaard versie 2 WUS standaard voor grote berichten.
9. de URL is opgedeeld in “Base URL” en “Sender URL” (afgifte-id), om tot de complete download URL te komen moeten deze 2 delen samengevoegd worden.


Het contractAfgiftenummer is een lang verwachte feature. B3Partners gaat dit in versie 2 van de BRMO implementeren. B3Partners gaat hiervoor een ontwerp maken. Een belangrijke vraag zal zijn: wat moet er gebeuren als er een berichtnummer ontbreekt. Moet het laden stoppen, hoe moet worden herstart, hoe wordt dit opgelost?
Zijn er ideeën hierover? Chris denkt dat het niet handig is om dit automatisch te laten herstellen. Als optie noemt hij: een bericht sturen voordat je verder kan. Automatisch herstellen moet je terug kunnen zien in het log.

Bij Provincie Limburg gaat dit via Yenlo - zij zullen zelf een oplossing hiervoor moeten maken. De verwachting is dat eind van het jaar versie 2 beschikbaar is.  (afgiftenummer wordt nu al meegestuurd vanuit Kadaster)

# 3. Kennissessie AVG

Jos Koper stelt zich voor. Hij werkt als functionaris gegevensbescherming bij  B3Partners. AVG (Algemene Verordening Gegevensbescherming) is een proces wat constant in ontwikkeling is. Jos geeft aan dat B3Partners voor ca. 90% klaar is en hoopt eind van het jaar ISO NEN27001 certificaat te kunnen behalen. 
Vervolgens geeft hij presentatie (powerpoint toevoegen)

Een aantal zaken worden besproken:
B3Partners als verwerker van data is een verantwoordelijke en daarom moet er een verwerkersovereenkomst met klant afgesloten worden. Met een aantal klanten heeft B3Partners inmiddels wel een verwerkersovereenkomst afgesloten. Maar nog lang niet met iedereen.

Verzoek aan alle aanwezigen: graag binnen je organisatie nagaan wat er allemaal nodig is ivm overeenkomst. 

Verwerker is verplicht datalek te melden aan de klant (eerst  moet de juiste/verantwoordelijke persoon gevonden worden (bellen/mailen) binnen de organisatie). Deze persoon is verantwoordelijk om dit binnen 72 uur te melden aan AP (Autoriteit Persoonsgegevens)

Soms worden de testbestanden gebruikt (bijvoorbeeld van TNT). Hoe moet je hiermee omgaan? Antwoord Chris: deze bestanden moet je pseudonimiseren (tools zijn beschikbaar)

Hoe wordt omgegaan met een testomgeving van een klant? Antwoord Chris: Alle testomgevingen worden bij B3P gepseudonimiseerd en ook alle data die nodig zijn voor verwerkingsproces. Dit wordt gedaan met een tool (xml wordt omgezet naar een ander soort xml) – deze tool is te vinden op github. 
Actie B3Partners: email sturen waar precies deze tool te vinden is. 

Soms wordt ETL gebruikt om privacygevoelige data door te sturen naar B3P (wij kunnen niet alle data scannen), klant moet dit melden omdat mogelijk de verwerkersovereenkomst aangepast moet worden.

Heeft B3Partners een verwerkerovereenkomst met Kadaster? Antwoord Chris: B3P niet, wel de klanten zelf. Kadaster is verplicht een verwerkersoverenkomst af te sluiten met de verwerker (in dit geval Provincie/Gemeente/Waterschap...)

# 4. Bespreken en beoordelen nieuwe set views voor BAG en BRK

overleg Zeeland (zie feedback op github): document toevoegen

Discussie over het verwijderen van letter of cijfer in “v2”. Besloten: versienummer wordt verwijderd
– koppeling tussen P8 en v2 – actie B3Partners
– hybride en ook niet hybride?: besloten: alleen wanneer het noodzakelijk is, voorlopig zo laten
– geometrie altijd gevuld: gebeurt al
Graag nog binnen 2 weken commentaar leveren en B3P neemt daarna contact op met P8

– data type en sleutel type komt niet overeen, soms komt id als nummer binnen en soms als tekst.
– Maaike Bos: oracle ipv bytes char – voor puntjes
– database nodig voor WOZ waarde – binnenkort beschikbaar – wordt aan gewerkt (zit er ook historie bij?)

# 5. Informatie over (aankomende) releases

zie lijst (toevoegen)
planning? Versie 1.6 binnen een maand beschikbaar en versie 2.0 in oktober/november

# 6. Voortgang/aandachtspunten implementatie

P8 – mogelijk ook via B3P (ook beheer) tegen betaling

# 7. Rondvraag  

Applicatie van KVK-wordt gebruikt voor het exporteren naar excel, via ETL tool kunnen uit database dit soort lijsten gemaakt worden.
Actie: schermapplicatie (losse admin applicatie) maken- waarmee je info uit BRMO kunt bevragen. Via Flamingo kan dit, maar niet bij iedereen wordt Flamingo gebruikt. 
Behoefte! Raadpleegtool maken
Waterschap Dommel zal op bezoek gaan bij Overijssel waar Flamingo gebruikt wordt om daar de mogelijkheden te verkennen.

Actie Chris: verwerkerersovereenkomst aan Ali (PNB) sturen
– Aart – budget voor Fla5
– Hein – wens: in aparte schema wordt afgeschreven via geoserver   