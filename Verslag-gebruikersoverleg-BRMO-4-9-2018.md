BRMO en Flamingo overleg 4 september 2018

Leidseveer 2, Utrecht (BIJ12)

Aanwezig:


      
    • Margot Quist (Gemeente Gouda)
    • Edwin van Vugt (Waterschap De Dommel)
    • Mark Wolters (Veiligheidsregio Limburg-Noord)
    • Hein Peeters (Provincie Zeeland)
    • Chris van Lith (B3Partners)
    • Ab Tuyp (B3Partners)
    • Kees-Jan Lammers (B3Partners)
    • Daniel van den Berg (Gemeente Gouda)
    • Aart Allemekinders (Provincie Zeeland)
    • Karel van Buul (Provincie Gelderland)
    • Youri Soemers (Provincie Limburg)
    • Clémence Janssen-Verjans (Provincie Limburg)
    • René Wassink (Provincie Gelderland)
    • Menno van der Busse (Provincie Noord-Brabant)
    • Arne Peters (Gemeente Tynaarlo)
    • Ed van der Linden (Gemeente Vlaardingen)
    • Herbert van Hulten (Gemeente Vlaardingen)
    • Dennis Flikweert (Gemeente Goeree-Overflakkee)
    • Dianne van Eijndhoven (Waterschap De Dommel)
    • Ali Raziei (Provincie Noord-Brabant)

Afwezig:

      
    • Wim Kosten (Provincie Zeeland)
    • Jos Backus (Waterschap De Dommel)
    • Jeroen Rijkse (Gemeente Gouda)
    • Rinny van der Meulen (Provincie Overijssel)
    • Marco van Antwerpen (Provincie Zeeland)
    • Guust Vriends (Provincie Noord-Brabant)
    • Boudewijn de Hoop (Omgevingsdienst Rivierenland)
    • Martjan Hendriks (Provincie Gelderland)
    • Reinder Hoekstra (Provincie Overijssel)
    • Maaike Bos (Provincie Drenthe)
    • Dick Vastenhoud (Wetterskip Fryslan)
    • Reinier van den Anker (Provincie Overijssel)
    • Andre Weijmer (Provincie Overijssel)
    • Carel Stortelder (Provincie Gelderland)
    • Johan Pruim (Provincie Flevoland)
    • Stef Erftemeijer (Gemeente Maassluis)
    • Maarten Berkhout (Gemeente Midden-Delfland)
    • Corné Hogerheijde (Provincie Drenthe)
    • Marieke de Jong (Provincie Flevoland)
    • Rika Rijnberg (Provincie Drenthe)
    • Jacques Zeguers (Provincie Limburg)
    • Mario van Wanrooij (Veiligheidsregio Limburg-Noord)

# 1. Opening
Chris  opent  de  vergadering  en  heet  de  aanwezigen  welkom.  

Daniël  van  den  Berg  en  Edwin  van  Vugt  nemen  voor  het  eerst  deel  aan  dit  overleg.  Zij  stellen  zich  kort  voor:  

Daniël  werkt  bij  de  Gemeente  Gouda  als  functioneel  beheerder  geo-informatie.  Edwin  werkt  bij  het  

Waterschap  De  Dommel  als  informatie  analist  (projectleider  BRMO)

# a. vaststellen agenda
De  agenda  wordt  vastgesteld  met  de  toevoeging  van  de  volgende  onderwerpen:  

–  aansluiten  op  de    LV  WOZ  (opmerking  Zeeland)  en

–  BRMO  uitbreiding:  CAD  kaarten  (opmerking  Vlaardingen).

# b. verslag vorig overleg
Bij  punt  1.  staat:  

Bij  Provincie  Limburg  gaat  dit  via  Yenlo  -  zij  zullen  zelf  een  oplossing  hiervoor  

moeten  maken...  

Correctie:  Ook  bij  Zeeland  en  Overijssel?  gaat  dit  via  Yenlo

# 2. Terugkoppeling contact met P8
P8  is  een  webapplicatie  ontwikkeld  door  I-Real  (tbv  administratie  vastgoed  objecten)  en  wordt  gebruikt  bij  de  provincies.  B3Partners  heeft  views  gemaakt;  wensen  zijn  besproken  met  P8.  
Koppelen  aan  BRMO  lukt waarschijnlijk  wel  op  een  paar  punten  na  (er  zijn  bijvoorbeeld  percelen  zonder  rechten  ontdekt).  Zodra  er  een oplossing  komt  volgt  ontwerp.

P8  gaat  zorgen  voor  paginering  op  WMS  –  >  WFS  (structuur  wordt  gelijk  aan  de  onderliggende  views)

P8  heeft  test  sets  van  B3P  ontvangen    (zij  hebben  toegang  tot  deze  views),  deze  gaan  ze  beoordelen.

Alle  oude  views  worden  geüpdatet.  Daarna  wordt  er  gewerkt  met  alleen  de  nieuwe  views.

Vraag  van  Edwin  van  Vugt:  hoe  zit  het  met  de  beveiliging  P8  +SAAS?

WFS  is  goed  beveiligd;  BRMO  bevat  gevoelige  info  –  oplossing:  AVG  views  in  een  aparte  database?  
(P8  heeft  gevoelige  info  nodig)

# 3. Release 1.6
NHR  3.0  ondersteuning  (NHR  stopt  met  vorige  versie)

BGT  mutatie  service  is  geïmplementeerd  als  beta,  het  duurt  waarschijnlijk  nog  een  tijd  voordat  dit  bij  

Kadaster  in  productie  gaat

nieuwe  versie  views,  besluit:  hetzelfde  hoofdschema  wordt  gebruikt,  anders  te  veel  complicaties  bij  

verschillende  databases

Vraag:  Waar  zijn  views  te  vinden?  Antwoord:  op  wiki:  Handleidingen–>  Ontsluiting  van  de  data

(https://github.com/B3Partners/brmo/wiki/basisviews_v2)

Alle  info  van  Kadaster  wordt  toegevoegd  aan  de  views.  Kadaster  levert  soms  onvolledige  data  
(kan  geen  “date”  gekoppeld  worden  aan  views)

en  veel  andere  verbeteringen

# 4. Informatie over (aankomende) releases

aankomende  release  2.0  krijgt  nieuwe  Kadaster  koppeling  en,  indien  mogelijk,  NHR  mutaties.

Bij  de  provincies  is  het  problematisch  de  WOZ  data  te  verkrijgen  aangezien  ze  geen  belasting  taak  hebben.

–  Waterschap  de  Dommel:    implementatie  van  de  BRP  (tbv  belasting  taak)  gaat  moeizaam.  Verwachting  is dat  de  WOZ  data  niet  voor  het  eind  van  het  jaar  binnen  zijn.  Wat  zou  de  ideale  situatie  zijn?  GBA  in  bulk naar  binnen  halen;  maar  dit  mag  niet  .  Aansluiten  via  ESB?  (optie:  maandelijks  de  actuele  sets  nul-stand inladen,  en  dagelijks  alleen  de  verandering  mutaties  inladen.

Nieuwe  handleiding  komt  in  versie  2.0.  

Actie:  Bestand  “Rapport  Data  kwaliteit  Drenthe”  toevoegen!

# 5. Voortgang/aandachtspunten implementatie

Bijzonderheden  implementatie  BRMO:

–  Limburg  (Youri):  ze  hebben  en  oplossing  bedacht  voor  klant  afgifte  nummer;  
check  of  ze  alles  binnen  krijgen;  GDS  –  nummering  per  abonnement;  op  GDS  aansluiting  kun  je  zien  of  alles  binnen  is

BRMO  koppeling  van  andere  gebruikers  is  meestal  rechtstreeks  op  GDS,  oplossing  van  Limburg  daar  niet  bruikbaar.

BRMO  moet  transparant  zijn;  waar  verantwoordelijkheid  voor  het  check  nummer?  
Dit  moet  goed  ontworpen  worden  in  v2  van  de  BRMO.

B3P  geeft  aan  dat  maatwerkviews  vanaf  versie  2  niet  meer  standaard  ondersteund  worden.  
Hiervoor  moeten expliciete  afspraken  gemaakt  worden.

# 6. Rondvraag

Ed:  is  het  mogelijk  om  aanpijlingsgegevens  in  de  BRMO  op  te  nemen  voor  het  maken  van  CAD  kaarten  (met perceelnummers  en  andere  gegevens).  

Ed  zal  een  voorbeeldbestand  sturen  naar  Chris.

Dennis  heeft  een  aanvullende  vraag  over  het  omzetten  van  objecten  naar  een  lijnen  bestand.  Als  dit  met  de  huidige  BRK  objecten  wordt  gedaan  dan  ontstaan  dubbele  lijnen,  waarvan  er  dan  1  weggegooid  moet  worden:  wat  wordt  nou  precies  weggegooid?  Voorlopige  grens  of  definitieve  grens?  
Probleem  niet  geheel duidelijk.  Dennis  zal  een  voorbeeldbestand  mailen  naar  Chris,  B3Partners  gaat  dit  onderzoeken






# Flamingo overleg



# 1. Opening en vaststellen agenda 
Foutje in agenda: in Fl 5.3.x zou getrapte zoeker zitten, maar die zit al in 5.2.0.
Plaats goed, op Github of moet het op Flamingo?

# 2. Verslag vorig overleg
Kan presentatie van vorige keer alsnog geplaatst worden? Features etc. 

# 3. Flamingo 5.2.0
Eind juni uitgekomen. 
Dit is nieuwe, geteste, stabiele versie. 
Uit tests voortgekomen bugfixes zitten in v 5.2.1. 

Interessante dingen bijgekomen:
- lijst attributen bij kaart printen

In stylesheets voor prints zijn nog wat probleempjes op te lossen.
Voorstel mbt eigen logo: ? 
Snelste manier = stylesheets aanpassen, ook met logo’s etc 

Kees-Jan(KJ) toont beelden met buurtenlaag, feature report 
Mogelijk: bij pand meerdere verblijfsobjecten opvragen, per applicatie kan apart stylesheet worden gemaakt (in aparte viewers te tonen). 
Vraag Ed: is dat ook een component in Flamingo? KJ toont component FeatureReport. 
Onder Configuratie (scroll down) > Filter : aangeven voor welke kaarten hij moet werken. 
Vraag Ed: hoe zit XSL in elkaar? KJ toont op scherm een document vol tags. 
Verzoek KJ: als je hier geen behoefte aan hebt, laat het ons weten, dan maken wij het voor elkaar.
Kolommen in PDF (aangevinkt: related) hebben nog weleens de neiging ‘van papier’ te vallen. Hieraan wordt gewerkt. 
Vraag Dennis: is staand/liggend een optie? Nee, dit geef je aan in XSL (width/heigth tags). 

- Spatial filter

KJ toont testviewer Vlaardingen, lagen Gemeente en Antenne register. KJ toont middels rechthookicoon (spatial filter) hoe antenneregister in bepaald gebied kan worden getoond

- Getrapte zoeker

KJ toont demo Vlaardingen met kaarten Buurten, Gemeenten aangezet.
In tab Filter kan bv gemeente ‘s Gravenhage, Archipelbuurt uitgefilterd worden. 

Vragen/opmerkingen: 
– tabblad Filter zou eigenlijk Zoeken moeten heten? 
      
– gebruiker ziet nergens dat er een Filter actief is. Kan in viewer zichtbaar gemaakt worden dat een filter geactiveerd staat met symbooltje o.i.d.?
      
– context icoontje ipv op naam klikken?
      
– Zijn labels importeerbaar van een voorgaand jaar? Nee. Of uit attributenlijst te halen? 
      
Verzoek: voorbeelden mailen aan support@b3partners.nl 
      

- Measure component – halo

Vragen/opmerkingen:

– printformaten? A1 komt nog, A3, A4 beschikbaar. 
(Halo = wit tekstveldje dat aan muiscursor geplakt zit en aantal vierkante meters toont tijdens het tekenen van polygonen of lijnen)

– Hoe kan ik link ‘Meer...’ verwijderen? 
Antwoord: ConfiguratieFeature Info > tab Configuratie


– De gewone zoeker mist soms object, waardoor het niet lijkt te werken. 
Timer die (in perioden naar keuze) data reset, kan aangezet worden. 
Applicatie herstart is dan noodzakelijk, dus even niet bereikbaar. 
      
# 4. Flamingo 5.3.x en nieuwe features

- Mobiele app

Behoefte voor mobiele applicatie – voor bv controles in het veld – was aanwezig. 
KJ toont VRU_demo viewer. Met paaltje dat aangezet kan worden. Rechts in scherm tabs: Bewerk paaltjes, Legenda. Bedoeld voor gebruik in dagelijkse praktijk, lees: in de buitenlucht? 


Kan er ook een foto worden geupload en wordt deze in database opgeslagen? 
Er is een functionaliteit om bestand te uploaden; komt in Flamingo datadirectory terecht. 
Is mogelijk instelbaar, maar nog niet getest. 


Blijft de uploadkoppeling zichtbaar als historie?

- Upload functionaliteit

KJ toont kaart. 
Je bent eigenlijk een component aan het bewerken in Edit mode. 
Plaatje: ‘Buurten’ toont tv testbeeld. 

Vragen/opmerkingen:

Je kon kolommen en bestandsnamen toevoegen met linkje in apart tabblad. 
Kan die ook in feature info worden ingesteld?

KJ toont kaart Playadvisor waarop locaties speelplekken voor burgers zichtbaar zijn in een gemeente. 

Komt upload in database?
Nee, in database slechts linkje naar plaats waar img is opgeslagen. 


In Geoserver zijn ook rechten op WMF en WMS toe te kennen, maar meeste gebeurt in Flamingo. Je kunt een extra groep maken, bv. ‘Editors’ die bv alleen de Edit groep mag zien. 
Kunnen die dan gelijktijdig werken – geen tweede laag aanmaken nodig? Ja. 

- Download WKT
Wikipedia: Well-known text (WKT) is a text markup language for representing vector geometry objects on a map, spatial reference systems of spatial objects and transformations between spatial reference systems. 

Specifiek component om WKT op te halen. Was ooit specifieke wens v/e klant. Discussie/behoeftepeiling om dit evt. generiek te gaan maken. Is dit voor meer klanten bruikbaar? 

Je tekent een figuur, waarbij een popup schermpje volgt: 3 velden invullen: 
    • Type Download 
Bv: BRK
    • Bestandsnaam
Vrij invullen
    • E-mailadres
Hieraan wordt info gestuurd na knop Sla Op

Vraag aan vergadering: is dit iets waar je behoefte aan zou kunnen hebben? 
Geopperd: mogelijk bij een object waar je geen geometrie van hebt.

- Tekencomponent
Is nog in ontwikkeling en werkt momenteel niet optimaal, dus geen demo. 
KJ toont scherm tekencomponent; figuren op de kaart kunnen worden getekend met stippellijntjes, lijntype, lijndikte, puntgrootte enz enz. 

# 5. Viewers voor mobiele apparaten
Instellingen in layout
Flamingo is oorspronkelijk een desktop applicatie.
Verschillende webpagina’s voor diverse systemen als Android etc. 
Opties als bv.:
    • attributenlijst tonen wanneer scherm groter is dan [nnn x nnn] pixels
    • menuknop waarmee je TOC ‘oppupt’

# 6. Actiepunten
Onderzoek downl gerelateerde features in .cxv of .xlsx

Bugs spatial filter 

Touch screens en Flamingo 
Probleempje met OpenLayers 2 – kan niet omgaan met gemixte signalen (muisklik / vingerklik)

Highlight objectinformatie
Als iemand dit graag wil, moet urenschatting worden gemaakt. 
Was volgens Ed wel gemis. 

      Voorstel Dennis: ureninschatting met intekenlijst rondsturen. 
      
Data filter – zoek op deel woord met wildcard
(Lijkt bug, ticket aangemaakt in Github)

Kaart grijs – naast component geklikt
(Component bleef zichtbaar, kaart werd grijs. Is opgelost.)

Vraag Dennis:
Bushaltes en huurzaaltjes? 
Soort Google maps-achtige functie om functionaliteiten te verbinden?

Vraag Ed:
Zouden autorisaties kaartlagen in Flamingo makkelijker kunnen? Graag...
Nu autorisatie toekennen in zowel gegevensregister als bij applicatie
Wordt aan gewerkt, aldus KJ.


# 7. Sluiting