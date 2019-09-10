BRMO en Flamingo overleg 3 september 2019
Leidseveer 2, Utrecht (BIJ12)

Aanwezig:     
* Margot Quist (Gemeente Gouda)
* Reinier van den Anker (Provincie Overijssel)
* Hein Peeters (Provincie Zeeland)
* Chris van Lith (B3Partners)
* Kees-Jan Lammers (B3Partners)
* Daniël van den Berg (Gemeente Gouda)
* Martjan Hendriks (Provincie Gelderland)
* Youri Soemers (Provincie Limburg)
* Herbert van Hulten (Gemeente Vlaardingen)
* René Wassink (Provincie Gelderland)
* Arne Peters (Gemeente Tynaarlo)
* Dennis Flikweert (Gemeente Goeree-Overflakkee)
* Maaike Bos (Provincie Drenthe)
* Mark Wolters (Veiligheidsregio Limburg-Noord)
* Karel van Buul (Provincie Gelderland)
* Boudewijn de Hoop (Omgevingsdienst Rivierenland)
* Josje Nijenhuis (Omgevingsdienst Rivierenland)
* Anton Vissers (Agel)
* Menno van der Busse (Provincie Noord-Brabant)
* Daan van de Veen (Provincie Overijssel)
* Martin Robesin (Veiligheidsregio Zeeland)
* Jos Backus (Waterschap de Dommel)
* Guust Vriends (Provincie Noord-Brabant)
* Edwin van Vugt (Waterschap de Dommel)

# Verslag BRMO-gebruikersoverleg:

# 1. Opening
Chris opent de vergadering en heet de aanwezigen welkom. 

 a. vaststellen agenda

De agenda wordt vastgesteld met de toevoeging van volgende onderwerpen:

 * LV_WOZ

 * Postcodekaart

 * proef BGT mutaties

 * Gebruik mailinglijst Gebruikersoverleg aanpassen?

Deze onderwerpen worden besproken bij punt 7. 

 b. verslag vorig overleg

Het verslag van vorige keer (19 februari 2019) wordt goedgekeurd.

 
# 2. Impact en transitiepad naar de nieuwe BRK levering
* Evolutie, geen revolutie
* XML blijft grotendeels hetzelfde
* Velden worden toegevoegd of krijgen ander type
* Aantal stukken wordt verminderd, nog geen overeenstemming over methode
* Appartement recht krijgt directe relatie met grondperceel
* Views sneller!
* Subjecten welke geheim moeten blijven krijgen allemaal hetzelfde ID
  * Voorlopig akkoord van de aanwezigen
  * De BRMO-gebruikers gaan intern na of dit een probleem gaat opleveren, feedback via de lijst.
* Mogelijk functionele impact
* Planning is losgelaten
* Nieuwe planning nog niet bekend 
# 3. Controlemodule
* Controle obv Kadaster leveringssheet
  * Periodiek bij Kadaster spreadsheet opvragen met alle beschikbaargestelde en geleverde mutaties
  * Module leest spreadsheet en levert een rapport als PDF
  * Er wordt gecontroleerd of alle mutaties bekend zijn binnen de BRMO en er wordt gecontroleerd of deze zijn getransformeerd naar de database
  * Op basis van afwijkingen kunnen naleveringen worden opgevraagd
  * Rapport kan gearchiveerd worden ikv vastlegging van de kwaliteit
  * Gereed en wordt nu getest
* GDS2 met volgnummer
  * Nieuwe GDS2 ondersteunen door opslaan volgnummer bij laadproces
  * Monitoringsproces dat automatische gescheduled kan worden na een ophaalproces bij Kadaster
  * Dit monitoringproces controleert of per contract een opvolgende nummerreeks is binnengekomen, indien een fout dan
    * stuurt dit proces een email naar de beheerder en
    * zet een vlaggetje gezet bij het record met het niet-opvolgende nummer.
  * Transformatieprocessen werken niet voor dit contractnummer zolang dit vlaggetje er staat
    * Optie om transformatie toch door te laten gaan
  * De beheerder moet nu actie te ondernemen
    * het ontbrekende bericht op te halen of 
    * het vlaggetje zelf weg te halen. 
  * Automatische transformatieproces start weer
  * Handmatig transformeren blijft altijd mogelijk
  * Wordt nu gebouwd (binnen ca. 2 weken klaar)
* Gelderland is nu aan het testen, Zeeland start komende week
# 4. Aanpassen RSGB om nationaliteit en landen codelijsten te gebruiken
* In het rsgb model is de land tabel beschikbaar om landen onder te brengen deze is (op dit moment) niet gevuld bij gebrek aan een eenduidige bron die alle waarden kan leveren, voor nationaliteit (tabel nation) geldt hetzelfde een beetje.
  * tabel subject heeft een FK naar land voor verblijfsadres 
    * daarin moet de iso code worden gevuld
  * ingeschr_nat_prs heeft ook FK's naar land voor geboorte/sterf land
    * ook daar iso code en niet BRP code
* die koppeling op iso code komt op meer plaatsen voor
* mogelijk een ontwerpfout van VNG/KING is die niet triviaal te fixen is
* BRP gebruikt de iso code niet
  * een eigen code lijst (https://publicaties.rvig.nl/)

`<GbaPersoon:geboorteland>
  <Typen:code xmlns:Typen="./imkad-typen/v20120201">6030</Typen:code>
  <Typen:waarde xmlns:Typen="./imkad-typen/v20120201">Nederland</Typen:waarde>
</GbaPersoon:geboorteland>`

* kadaster gebruikt de iso code ook niet

`<Persoon:woonlocatie ...>
  <Adres:KADBuitenlandsAdres ...>
    <Adres:land>Sint Maarten</Adres:land>
  </Adres:KADBuitenlandsAdres>
</Persoon:woonlocatie>`

* Aanwezigen zien geen probleem in de huidige situatie, omdat het niet over meerdere registraties overstijgend wordt gebruikt.
  * De BRMO-gebruikers gaan intern na of dit zo kan blijven, feedback via de lijst.

# 5. Voortgang P8
* P8 heeft service klaar waarmee externe service getest kan worden
* B3Partners heeft service klaar welke door P8 gebruikt kan worden
* Koppeling door P8 met onze service heeft nog niet plaatsgevonden
* Voor release van BRMO 2.0 wordt deze test gedaan en bugs geplet

* Mededeling EvV: Waterschappen hebben P8 opdracht gegeven om een Stuf-BG-3.10 koppelvlak te maken
# demo van de nieuwe basisviews: link volgt

# 6. Informatie over  release 2.0
* Metadata voor nieuwe/verbeterde basis views
* Verbeterde GBA (stuf bg 204) lader welke ook mutaties kan verwerken (voorheen alleen toevoegingsberichten)
* Controle module voor brk berichten
* Upgrade van de koppeling met GDS2 naar r.20170401
* Ondersteuning voor Apache Tomcat 9.0.x
* Ondersteuning voor Java 11

* opmerkingen
  * Percelenkaart: zo simpel mogelijk (vlak dekkend en zonder dubbelen)
  * Neven adressen tabel(bestaat wel als een aparte view)
  * Bij Drenthe NHR views beschikbaar. Graag doorsturen naar B3P - kan worden vergeleken of toegevoegd

# 7. Actiepunten

* LV_WOZ 
 Planning? Expertise van Kadaster gebruiken? A.s. vrijdag telefonische afsprak. Dit onderwerp komt op de agenda in onderling overleg tussen Dommel en B3p.
* Proef BGT mutaties
Beta versie ok, maar nog niet op productie bij PDOK, ook nog geen planning. Er is wel behoefte, maar B3P kan helaas verder niks doen
* Postcodekaart
Behoefte bij Zeeland. Geodan heeft wel een maar dit is closed source. Is er wel een opdendata versie beschikbaar? Wel om te downloaden maar is geen officiële obv BAG postcodekaart genereren. Zijn er wel bedrijven die mee willen financieren? Het bedrag is ca. € 4.000. Actie: Chris zal een email hierover sturen

* Gebruik mailinglijst BRMO/Flamingo gebruikersoverleg aanpassen? Sommige mensen vinden het niet handig dat deze lijst gebruikt wordt voor het versturen van de uitnodigingen/agenda’s voor overleg (ze zien alle aan- en afmeldingen)
Deze lijst wordt ook gebruikt als een discussieplatform en ieder lid mag een bericht plaatsen. B3P onderzoekt mogelijkheden.

# 8. Rondvraag

* Maaike Bos: volgorde nieuwe mutaties/ standlevering klopt niet
  * Wordt als stand (geen datum) of mutatie (kijkt naar datum) ingelezen? Maaike stuurt een email hierover (er wordt een ticket aangemaakt bij  B3P)
* Martjan: combinatie ArcGis en PostGIS geeft problemen, hebben anderen ook problemen, nee maar er wordt meestal een kopie gemaakt.

# 9. Sluiting
 

Pauze (Lunch) 12.00 - 13.00 uur

 

 


# Verslag Flamingo/Tailormap-gebruikersoverleg:

 


# 1. Opening en vaststellen agenda

Kees-Jan opent de vergadering en heet de aanwezigen welkom. Martin Robesin neemt voor het eerst deel aan het Flamingo/Tailormap overleg. Martin werkt bij Veiligheidsregio Zeeland als functioneel beheerder. 

# 2. Verslag vorig overleg 

 Vanwege een landelijke staking NS geen overleg op 28 mei; wel een Nieuwsbrief. Geen opmerkingen hierover. 

# 3. Discussie Tailormap structuurverbetering

* koppeling kaartlagen en attributen

Actiepunten:
 
B3P gaat uitzoeken of het mogelijk is om op serviceniveau lijst van attribuut bronnen te genereren en aan te geven of deze geupdate moeten worden (bv via vinkvlakken).

Handleiding met geavanceerde functies opstellen.

* startkaartbeeld

Actiepunten:
bij mash-up boomstructuur met kaartlagen weg halen indien mogelijk

* configuratie lay-out met beschikbare componenten

Configuratie van simple filter toegankelijk maken bij de kaartlagen in de boomstructuur met kaarten.

Actiepunt: Opslaan en Sluiten knop maken in de configuratie schermen van componenten om op die manier het configuratie scherm gelijk kunnen afsluiten. Daarnaast is het wenselijk om met de opslaan knoppen in de configuratieschermen ook gelijk de lay out op te slaan.

* Componenten

Simple filter:
Actiepunt: radiobuttons en vinkjes automatisch waarde ophalen uit database

Optioneel getrapte zoekers onzichtbaar maken.

In TOC zoeker toevoegen om in de viewer door kaartboom kunnen zoeken 
 
Search component: 
het is wenselijk dat je de knoppen krijgt om zoek ingangen te maken op basis van type zoekingang

Transparancy
onderzoeken of het mogelijk is om de configuratie van sliders te versimpelen of optimaliseren (dit probleem doet zich voornamelijk voor als er meerdere sliders geconfigureerd zijn)

Printcomponent- Status gelijktrekken printvoorbeeld en daadwerkelijk printje? Wordt uitgezocht en teruggekoppeld.

Edit - velden die niet gewijzigd mogen worden graag duidelijker (met kleur) aangeven. Nu zijn deze te licht grijs.


Bug geconstateerd?: zoeken door services in boomstructuur met kaarten- uitzoeken

* werkbank

Wordt versimpeld (thema’s worden samengevoegd)

# 4. Flamingo 5.6.0

Deze versie is (waarschijnlijk) beschikbaar in oktober.

* OpenLayers5 in 5.6.0

OpenLayers5 maakt gebruik op mobiele apparaten beter mogelijk, techniek is toekomst bestendiger, voorlopig blijft OpenLayers2 beschikbaar naast OpenLayers5.

* PDOK locatieserver versie 3 ondersteuning (o.a. zoeken op kadastrale percelen)

[github url naar locatieserver api](https://github.com/PDOK/locatieserver/wiki/API-Locatieserver#21matchen-van-straat--en-plaatsnamen)

* multi-edit

* Kleine zaken:

        * Cirkel tekenen bij het editten
        * Coördinaat component kan op een andere plek gezet worden
        * andere fixes

* Highlighten object 

* Keuze mogelijkheid aanbieden aan eindgebruikers mbt styling van kaartlagen

# 5. Sluiting
Nog uit te zoeken: Table of content; met een tekentje, 'i" oid aangeven dat filters, legenda's, transparancy sliders aanwezig zijn
