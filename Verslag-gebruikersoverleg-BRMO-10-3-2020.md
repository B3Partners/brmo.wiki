BRMO en Tailormap overleg 10 maart 2020
Leidseveer 2, Utrecht (BIJ12)

Aanwezig:  
      
    • Reinder Hoekstra (Provincie Overijssel)
    • Renier van den Anker (Provincie Overijssel)
    • Hein Peeters (Provincie Zeeland)
    • Chris van Lith (B3Partners)
    • Kees-Jan Lammers (B3Partners)
    • Daan van der Veen (Provincie Overijssel)
    • Daniël van den Berg (Gemeente Gouda)
    • Martjan Hendriks (Provincie Gelderland)
    • René Wassink (Provincie Gelderland)
    • Arne Peters (Gemeente Tynaarlo)
    • Herbert van Hulten (Gemeente Vlaardingen)
    • Youri Soemers (Provincie Limburg)
    • René Wassink (Provincie Gelderland)
    • Dennis Flikweert (Gemeente Goeree-Overflakkee)
    • Maaike Bos (Provincie Drenthe)
    • Mark Wolters (Veiligheidsregio Limburg-Noord)
    • Cas Callaars (Provincie Noord Brabant)
    • Sjoerd Harmsen (Veiligheids-en Gezondheidsregio Gelderland-Miden)

# Verslag BRMO-gebruikersoverleg:

# 1. Opening
Chris opent de vergadering en heet de aanwezigen welkom. 

a. vaststellen agenda

De agenda wordt ongewijzigd vastgesteld.

b. verslag vorig overleg

Het verslag stond op Github. Er zijn geen opmerkingen. 

# 2. Consultancy en beheertaken

## Beheertaken BRMO
- laden standlevering (periodiek)

BGT en BRK (updaten gegevens eigenaar) 

- Dagelijks controleren van mutatieberichten
(BAG, BRK, NHR)

- Opvolgen geconstateerde problemen

- Installatie van update's en bijwerken views/scripts/koppelingen met backoffice

Wat vinden de aanwezigen hiervan? Is er interesse?

Overijssel – zal deze diensten inzetten voor expertise

PLIM – op dit moment geen interesse maar waarschijnlijk iets voor in de toekomst.  Wat ook belangrijk is: Wat zijn de kosten hiervan?

Vlaardingen- deels, goed voorstel?

GGO – eventueel inzetten voor standen inladen (dat is zeker interessant). In juni komt er een aanbesteding.

Gouda – daar is het huidige contract inmiddels uitgebreid



## Consultancy
- Analyse van afwijkingen/fouten
- Analyse van beschikbare data
- Ontwikkelen business logic/regels

Binnenkort zal B3P een nieuwe dienst aanbieden, namelijk Consultancy. Momenteel lopen er sollicitatierondes (1 misschien 2 mensen worden aangenomen)

# 3. Discussie ontwikkelrichting BRMO

- Volgen van wijzigingen van BR’s

Format

Inhoud

- Af gaan wijken van RSGB

Modelmatig

Inhoudelijk

Voorbeeld: actuele bronhouder BGT

- Implementatie van HaalCentraal API’s

Use case?

- Toevoegen van business logica/regels

Omgevingswet

werkingsgebieden van objecten

signalering van mutaties

Ambitie – model vereenvoudigen, tussentabellen eruit halen = overzichtelijker

Nieuw model betekent meer verantwoordelijkheid qua documentatie richting B3P 
(naamgeving makkelijker maken, tabellen aanpassen)
Maar views zijn leidend!

Eerst moeten alle gebruikers naar versie 2.0 pas daarna worden de tabellen aangepast

Actie B3P – nieuwsbrief betreffende deze aanpassingen opstellen en naar de gebruikers mailen

Ambitie B3P: RSGB schema loslaten → oorspronkelijke BR terug laten komen waarbij de datakwaliteit zeer belangrijk is; daarnaast overzichtelijker

Vraag WS Fryslan mbt toevoegen extra kolom met (actuele) bronhouder in BGT (zit er nu niet in alleen de bronhouder die een object heeft gemaakt zit erin als onderdeel van de sleutel → objecten van bronhouder kunnen blijkbaar wisselen? Oplossing: datamodel aanpassen.

HaalCentraal→ use case is moeilijk na te bootsen

Plim: BRMO (architectuur) intern wordt eerst benaderd; geen hits? Dan extern heel NL via NHR
Schakelmechanisme in BRMO inbouwen/ API’s gaan implementeren – in gegevensmagazijn zetten?

Actie B3P: Voorstel hiervoor volgt

Toevoegen business logica (voorbeeld windmolens); omgevingswet (onderzoeken welke data wel/niet gebruikt mogen worden) – suggesties?

Actie B3P: nieuwsbrief opstellen, interesse peilen

# 4. Informatie over relese 2.0.1

- Maakt het mogelijk om laadprocessen toe te voegen met status STAGING_MISSING voor ontbrekende klant- of contractafgiftenummers
- Maak het mogelijk om automatisch transformeren te blokkeren bij STAGING_MISSING laadprocessen
- Een paar kleine fixes en aanvullingen in de RSGB views
- Een fix voor niet vullen van bestand_naam_hersteld
- Een fix voor een "Numeric Overflow"

# 5. Actiepunten
Maaike – nog niet
Zeeland – wordt weggehaald
LV WOZ – afrondende fase – onderdeel van BRMO

ticket van Drenthe ; transformatie stopt → door laten gaan ( oplossing zoeken)


Effect nieuwe versie browsers  FireFox/Chrome op BRMO?
Mailserver? Beheerapplicatie? 
Actie B3P: even checken

# 6. Rondvraag


# Verslag Tailormap gebruikersoverleg:

# 1. Opening en vaststellen agenda

Kees-Jan opent de vergadering en heet de aanwezigen welkom. De agenda wordt ongewijzigd vastgesteld.

# 2. Verslag vorig overleg

Geen opmerkingen.

# 3. Gezamenlijke ontwikkeling nieuwe functionaliteit

Kees-Jan stelt de vraag of de omschrijving van zijn voorstel overeenkomt met de ideeën van gebruikers?

Op zich wel. Er zijn 6 opdrachten samengebundeld. 
B3P gaat ook bijdragen.
Wie wilt mee betalen aan deze gezamenlijke ontwikkeling? Nog intern bespreken. Is uiteindelijk het bedrag per deelnemer te hoog, dan per losse onderdeel aanbieden. 

Actie B3P: email sturen naar de beheerders individueel : wil je wel/niet meedoen en max. bedrag opgeven.

Onderdelen duidelijk?
Spatial filter wordt uitgelegd- alleen kies kaartlaag en bij geavanceerde gebruikers meer opties

Simple filter – is het mogelijk om Zoek functie toe te voegen (alles op alfabet sorteren). Is dit wel mogelijk?

Vlaardingen: instelling Trasparancy: nu wordt dit ingesteld bij kaart niveau, kan dit op kaart laag niveau? Zo ja, hoeveel uur kost het realiseren.

Actie B3P: mogelijkheden uitzoeken (buiten dit overleg voorstel)

# 4. Onderzoek gebruikerstevredenheid (stageopdracht)

Sinds een maand lopen 4 stagiaires hun stage bij B3 Partners: Thijs Dolman, Mischa van Ek, Rutger ter Heide en Dominique Pril. Ze zijn 3de jaars studenten aan de Hogeschool Windesheim. Zij gaan een onderzoek doen naar gebruikerstevredenheid.

- Onderzoek wordt gedaan om punten te vinden waar het product Tailormap/Flamingo en de bijbehorende support verbeterd kan worden
- Interviews met beheerders
- Observeren hoe Tailormap/Flamingo gebruikt wordt

Na afloop worden de resultaten gepubliceerd.

Wie staat open voor een interview? Veel aanwezigen hebben hun contactgegevens doorgegeven aan de stagiaires, en vinden dit een goed initiatief van B3partners. 

# 5. Flamingo 5.6.0

 Gereleased
- Audit logging
- Zoeken op coördinaat
- Automatische velden in Edit
- EditBulk
- Highlight object
(Extended) FeatureInfo, (Direct) Search
- Meerdere WMS stylen

OpenLayers 5 zit er wel in maar is nog niet stabiel genoeg.
Verschil : knopje boven  + functionele verbetering – beter gebruik mob. Apparaten
OL5 verder testen. B3P heeft alleen de test scripts gevolgd, maar de gebruikers ontdekken meestal nog een aantal fouten. Verzoek aan alle gebruikers: testen

WFS 2.0 – nee, staat niet op de lijst
uitrol LCMS plot gaat wel problemen opleveren

Uitzoeken hoeveel uur

Audit loggin – voldoet aan de AVG standaarden. Interesse? Neem contact op met B3P.
Audit loggin: wat houdt dit precies in? Dit wordt opgenomen in Release note’s


Automatische waarde aanvinken:
– datum
– gebruiker

Actie B3P: wiki aanvullen

PDOK adres zoeker

Nieuw release FireFox/Chrome1.2 invloed Flamingo? Mocht je iets merken/ontdekken graag doorgeven aan B3P. Dan wordt het aangepast.

Actie B3P: Release note’s 5.6.0. maken– volgt!

# 6. Qgis Bridge plugin
- QGIS 3.12 plugin voor o.a. Geoserver
- Experimentele plugin: nog in ontwikkeling
- Workspaces, lagen, stijlen, iconen publiceren naar Geoserver
- Ondersteuning voor Geopackage
- Input gebruikersoverleg

Deze open source pluging is beschikbaar in test fase, Deze plugin past binnen de work flow van B3P; daarom wordt het doorontwikkelen hiervan ook door B3p gefinancierd 
Je kan hiermee heel makkelijk de symbolen verplaatsen

Gouda: Werkt deze plugin ook met Geopackage? Ja

Ideeën ikv doorontwikkeling? Graag doorgeven aan B3P

Deze experimentele plugin werkt op het moment van het overleg alleen in QGIS versie 3.12
Graag testen. Wees voorzichtig met het in productie nemen van deze plugin.

Ambitie: publiceren knop ontwikkelen – die gelijk updaten mogelijk maakt
TIP: naam QGIS wordt workspace in Geoserver (dus niet dezelfde naam geven!)


Wensen extra functies graag doorgeven aan B3P.

# 7. Sluiting


