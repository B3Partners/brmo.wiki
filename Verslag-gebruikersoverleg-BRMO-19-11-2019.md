BRMO en Tailormap overleg 19 november 2019
Leidseveer 2, Utrecht (BIJ12)

Aanwezig:  

    • Reinder Hoekstra (Provincie Overijssel)
    • Hein Peeters (Provincie Zeeland)
    • Chris van Lith (B3Partners)
    • Kees-Jan Lammers (B3Partners)
    • Daan van der Veen (Provincie Overijssel)
    • Daniël van den Berg (Gemeente Gouda)
    • Martjan Hendriks (Provincie Gelderland)
    • Clémence Janssen-Verjans
    • Youri Soemers (Provincie Limburg)
    • Paul Dekker (Gemeente Vlaardingen)
    • René Wassink (Provincie Gelderland)
    • Dennis Flikweert (Gemeente Goeree-Overflakkee)
    • Maaike Bos (Provincie Drenthe)
    • Mark Wolters (Veiligheidsregio Limburg-Noord)
    • Anton Vissers (Agel)
    • Cas Callaars (Provincie Noord Brabant)
    • Sjoerd Harmsen (Veiligheids-en Gezondheidsregio Gelderland-Midden) 


# Verslag BRMO-gebruikersoverleg:


# 1.  Opening

Chris opent de vergadering en heet de aanwezigen welkom. Dit is de laatste vergadering in 2019 (overzicht vergaderdata 2020 volgt).

  a. vaststellen agenda

De agenda wordt vastgesteld met de toevoeging van het onderwerp Haal Centraal (alternatief voor StUF) (bij punt 4)

  b. verslag vorig overleg

Youri heeft opmerking over punt 2:

_Impact en transitiepad naar de nieuwe BRK levering_
_Subjecten welke geheim moeten blijven krijgen allemaal hetzelfde ID _
    _• Voorlopig akkoord van de aanwezigen_

# 2. BRMO 2.0


   -  Nieuwe basisviews obv. gebruikersopmerkingen
   -  Ondersteuning voor Java 11
   - Update IMKAD waardelijsten
   -  Gebruik van GDS2 versie 20170401
   - Verwerking van klasse "waterschap" uit BGT GML light
   - Verbeteringen in de verwerking van StUF-BG 2.04 BRP berichten
   - Archief tabel voor zakelijk rechten
   - Controle module en GDS2 afgiftenummer scanner om BRK afgiftes te controleren
   - Tal van library updates



# 3. P8-koppeling

- Nieuwe basis views zijn basis voor koppeling P8
- Toegevoegd: integratietest P8

  - Geautomatiseerde aanroep door P8 van onze basis views met resultaat
  - Test is succesvol

- Openstaande issues:

  - Test dataset heeft slechts beperkt aantal mutaties en dus historie
  - Timestamp issue bij resultaat P8

# Controlemodule GDS2 afgifte

- Met de controlemodule kan een GDS2 afgifteoverzicht van Kadaster (in Excel formaat) worden gecontroleerd. Het resultaat wordt als PDF-bestand geleverd.


- Voor organisaties die een broker gebruiken die de originele bestandsnaam aanpassen dient de snelle update “Vul de herstelde bestandsnaam van BRK laadprocessen” worden gebruikt.

# Afgiftenummer Scannerproces

- Met deze controle kan bepaald worden of de range van contract- of klantafgiftenummers voor een bepaald GDS2 contractnummer volledig is

- Het log kan automatisch verstuurd worden via het MailRapportage aan de beheerder.

- Voor ontbrekende klantafgiftenummers kan een nieuwe ophaalpoging worden ingeregeld via het GDS2OphalenProces door een klantafgiftenummer range op te geven.

# Zakelijk recht archief

- Niet beschikbaar in RSGB, nu toch toegevoegd in BRMO

- Startdatum recht wordt opgehaald uit gekoppelde aantekeningen

- Archief wordt vanaf nieuwe versie opgebouwd (niet terugwerkende kracht)

- snelle update "Bijwerken ingangsdatum_recht zakelijk recht" voor bestaande rechten

# 4. StUF BG

- Naast kennisgevingen worden nu ook mutaties ondersteund

  - Principiele aanpassing in de basis van de BRMO omdat StUF BG alleen de wijzigingen doorgeeft van een entiteit

- StUF BG koppeling getest met een redelijk aantal soorten berichten, maar dus niet allemaal!

  - Verwijderberichten niet beschikbaar

# Toekomstige BRMO 2.1

- Release begin januari 2020, om snel ontbrekende functies uit te leveren

  - "ontbrekende" afgiftenummers in laadproces tabel zetten met een MISSING status

  - Automatisch transformeren van berichten (kunnen) blokkeren als er afgiftenummers ontbreken

# Ingevoegde onderwerpen:

 - Haal Centraal (alternatief voor StUF)

# 5. Actiepunten 

- De BRMO-gebruikers gaan intern na of het niet vullen van de Land tabel een probleem is, feedback via de lijst niet ontvangen. 

- Views voor NHR toevoegen, Drenthe stuurt voorbeelden ter bepaling van de behoefte = Nog niet gestuurd

- LV_WOZ Planning: proef met De Dommel via JNet = plan concreet

- Proef BGT mutaties zijn op kosten Drenthe uitgevoerd, Overijssel heeft nu opdracht gegeven om deze service zelf te bouwen. = wordt ook aan anderen gevraagd

- Postcodekaart is behoefte bij Zeeland. Zijn er wel organisaties die mee willen financieren? Het bedrag is ca. € 4.000. Actie: Chris heeft een email gestuurd. Aart moet beslissen.

- Gebruik mailinglijst BRMO/Flamingo voor gebruikersoverleg aanpassen? Expliciet info@b3partners.nl genoemd in uitnodiging.

# 6. Rondvraag

# 7. Sluiting



_Pauze (Lunch) 12.30 - 13.00 uur_



# Verslag Tailormap-gebruikersoverleg:


# 1. Opening 

Kees-Jan opent de vergadering en heet de aanwezigen welkom. Sjoerd Harmsen neemt voor het eerst deel aan het gebruikersoverleg. Hij stelt zich voor: Sjoerd werkt bij Veiligheids- en Gezondheidsregio Gelderland- Midden (VGGM) als functioneel applicatiebeheerder. 

# 2. Vaststellen agenda en verslag vorig overleg

De agenda wordt vastgesteld met de toevoeging van het onderwerp: Verbeteren van de printfunctie

Het verslag wordt goedgekeurd.

# 3. Tailormap 5.6.0.

Eerste testronde is bezig. Nieuwe verwachting releasedatum is 1 januari 2020

Er worden bij het upgraden van 5.4.x naar 5.6.0. geen problemen verwacht.

Opmerking PLIM: graag xy zoeker in 5.6.0 opnemen

Opmerking GGO: bug simpel filter (in 5.6.0. opgelost? → wordt op dit moment getest – nog uitzoeken

Opmerking VGGM: wordt WFS 2.0 ondersteund in Tailormap 5.6.0 ivm GEO4OOV. Antwoord: Nee, er zijn nog niet genoeg belanghebbenden die dit willen financieren.

# 4. Solr bug

Potentieel lek gevonden.
Zoeken op een karakter zorgde ervoor dat de eerste 250 zoekresultaten uit de zoekbron werden getoond

Probleem bij privacy gevoelige data
Er konden geen specifieke gegevens gezocht worden op deze manier

Opgelost in versie 5.4.6

Solr installaties zijn nog eens nagelopen

# 5. Geoserverexplorer plugin Qgis

Boundless plugin om lagen en stijlen naar Geoserver te pushen

- Verbeteringen door B3P

Voor Qgis 3 bruikbaar

Bugfixes

- Geoserver lagen openen en stijlen bewerken

- Nadelen:

Soms goed opletten waar wat ingesteld moet worden

ExternalGraphics worden niet opgepakt

(B3P heeft de bestaande Geoserver plugin doorontwikkeld voor Qgis3 en bugs gefixd; bij interesse email sturen naar B3p, zijn zorgen voor de levering)

# 6. Actiepunten

zie lijst (linkje toevoegen)

extra actiepunten:

– om de grootte van de configuratie schermen van de componenten aan te passen 

(Urenschatting wordt gemaakt)

– het zoeken door de kaartlagen heen bij het configureren van het simel filter

(Urenschatting volgt)

– versimpelen Spatial filtercomponenten

(Urenschatting maken)

Er moet een offerte opgesteld worden met alle actiepunten (voor beheer kant en eindgebruikers kant) waarop verschillende partijen kunnen inschrijven. Bij volgend overleg wordt besloten


# 7. Vragen

Soms duurt het lang om de configuratie van een component op te halen… 
Uitzoeken of dit versneld kan worden. 

# 8. Sluiting

   

