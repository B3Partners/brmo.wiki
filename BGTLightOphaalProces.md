Het BGTLightOphaalProces proces wordt gebruikt om [BGT GML Light downloads](https://www.pdok.nl/nl/producten/pdok-downloads/download-basisregistratie-grootschalige-topografie) 
te downloaden naar een directory op het bestandsysteem en in de staging database te laden.


## Configuratie
Bij het aanmaken van een nieuw BGTLightOphaalProces proces in de BRMO dient de archief directory te worden ingevuld, 
tevens is een lijst van grid ids van aggregatie nivo 0 nodig. De basis URL is vooraf ingevuld en hoeft niet te worden aangepast.
Verder kunnen (optioneel) een label en een [cron expressie](Geplande-taken-configuratie) worden gegeven.

![configuratie overzicht BGT GML Light ophaal proces](BGTLightOphaalProces.png)

Aangezien het koppelvlak van het Kadaster vrij langzaam is kan het zinvol zijn om meerdere jobs the maken die tegelijkertijd bestanden downloaden (verschillende verzameling grid ids), eea. afhankelijk de capaciteit van de server en bandbreedte.

## Grid ids bepalen met QGIS
Met behulp van QGIS kunnen voor een gebied de grid id's worden bepaald.
Laadt hiervoor de laag `https://www.pdok.nl/download/service/tileinfo.json?dataset=bgt&format=citygml` als geojson in QGIS, zorg dat de projectie op Rijksdriehoek (EPSG:28992) wordt ingesteld voor de laag.
Maak vervolgens een selectie in deze laag met bijvoorbeeld een provincie begrenzing (bijvoorbeeld met de Select by location tool) en exporteer de selectie aar CSV.
Uit de csv kan de lijst met ids worden gehaald. 

  - [QGIS project](BGTLightOphaalProces.qgs)
  - [voorbeeld csv export Drenthe](BGTLightOphaalProces.csv)

Als de server niet naar PDOK kan verbinden kunnen de grids "met de hand" worden opgehaald en via een [[BGTLightDirectoryScanner]] wordn ingeladen.
voor mogelijke scripting zie: https://github.com/B3Partners/brmo/blob/master/bgt-gml-loader/src/test/resources/nederlandmultizip/README.md


![qgis met selectie](BGTLightOphaalProces-qgis.png)


beschikbaar vanaf versie 1.3.4
