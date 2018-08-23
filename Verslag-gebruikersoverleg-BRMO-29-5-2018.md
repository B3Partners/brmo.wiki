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

1. BRK: toevoegen klantAfgiftenummer
    * In bericht en selectiecriterium
    * Implementatie in versie 2
    * Transformatie stopzetten?
    * Onderhoudsproces voor ontbrekende berichten
2. BRK: updates subjecten
    * Ongekoppelde subjecten krijgen updates
    * Gekoppelde subjecten alleen bij wijziging object, niet bij verhuizing of overlijden
3. BRK: alleen gerefereerde stukdelen
4. BAG: inhoudelijke wijzigingen
    * Geen grote invloed op BRMO
    * Implementatie na versie 2

Het afgiftenummer is een lang verwachte feature. B3Partners gaat dit in versie 2 van de BRMO implementeren. B3Partners gaat hiervoor een ontwerp maken. Een belangrijke vraag zal zijn: wat moet er gebeuren als er een berichtnummer ontbreekt. Moet het laden stoppen, hoe moet worden herstart, hoe wordt dit opgelost?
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

1. Versie 1.6.0:
    * verwerking van Stuf BG 2.04 en GBA-V Persoonslijst formaat berichten om BRP/GBA gegevens te laden in de brmo
    * mogelijkheid om de applicatie logfile te bekijken/downloaden via de webinterface
    * nieuwe views met appartementsrecht en onroerende zaak gekoppeld aan bag adres
    * bugfixes, update stamtabellen (gemeente,buurt,wijk,nationaliteit), verbeterd afhandelen van duplicaat berichten op GDS2
2. Versie 2.0:
    * ondersteuning voor de nieuwe versie van het GDS2 koppelvlak 
    * refactoring en vereenvoudiging van alle views
    * WOZ via Stuf WOZ

Planning: Versie 1.6 binnen een maand beschikbaar (is augustus geworden) en versie 2.0 in oktober/november (wordt einde jaar).

# 6. Voortgang/aandachtspunten implementatie

B3Partners neemt contact op met P8, zodat de koppeling gestroomlijnd kan worden – mogelijk via B3P (ook beheer) tegen betaling.

# 7. Rondvraag  

WS De Dommel heeft behoefte aan een schermapplicatie (losse admin applicatie) waarmee je info uit BRMO kunt bevragen. Via Flamingo kan dit, maar niet bij iedereen wordt Flamingo gebruikt. De Dommel zal op bezoek gaan bij Overijssel waar Flamingo gebruikt wordt om daar de mogelijkheden te verkennen.
De mogelijkheden c.q. behoefte zullen worden onderzocht.

## Deel II Flamingo overleg

#  1. Opening en vaststellen agenda

Kees Jan Lammers (B3Partners) opent de vergadering. De agenda wordt vastgesteld.

# 2. Introductie overleg en verwachtingen

Naar aanleiding van het succes van de BRMO-gebruikersoverleggen is er gevraagd of dit ook wenselijk was voor Flamingo. Dit bleek het geval te zijn, vandaar dit eerste overleg. Kees Jan stelt zich voor. Hij werkt bij B3Partners als technisch supportmedewerker en is gespecialiseerd in Flamingo. 
Doel van dit overleg: Verdere ontwikkeling Flamingo5 bespreken, ervaring gebruikers meenemen, toelichting geven van nieuwe features, bespreken van ontwikkelingen in het werkveld

# 3. Nieuw release beleid Flamingo5

Vraag: waar kun je zien welke versie Flamingo op je computer draait? Antwoord: Ga naar je viewer-admin, en zet achter die URL: /about.jsp. Het resultaat is dan: https://[DOMEINNAAM]/viewer-admin/about.jsp

B3Partners heeft een nieuw beleid ingevoerd mbt releases van Flamingo5. 
Maandelijks- bug fix release + nieuwe features. Een maand voor het maken van een stabiele release vindt er een feature freeze plaats: er worden geen nieuwe features toegevoegd. B3Partners gaat de laatste instabiele versie uitgebreid testen en er vinden bugfixes plaats. Na het releasen van de stabiele versie kunnen er in volgende instabiele versies weer nieuwe features toegevoegd worden. Twee- of driemaal per jaar worden stabiele versies gereleased.

Vraag: hoe lang worden releases ondersteund? Antwoord: maximaal 1 jaar (of 2 releases terug), maar mocht het nodig zijn ook wat langer.

Nieuw versiebeleid: In het verlengde hiervan zijn we ook een beter versiebeheersysteem aan het opzetten. Regelmatig zullen jullie (wanneer wij de applicatie hosten of onderhouden) van Ab Tuyp een berichtje ontvangen dat we een nieuwe versie van applicaties op een test-server willen zetten. Nadat deze door jullie doorgetest is, zal deze dan ook naar productie gaan. 
Nummering van de versies wordt als volgt:

even nummers : bijv.5.0, 5.2 = stabiele versie
oneven: 5.1 = bugfixing + features

Vraag: wat is bijvoorbeeld 5.2.1? Antwoord: bugfix van stabiele releases

Vraag: Welke versie van Postgres en Tomcat wordt ondersteund? Antwoord: Postgres 10 & Tomcat 8.5

