Vanaf versie [1.3.2](https://github.com/B3Partners/brmo/releases/tag/brmo-1.3.2) biedt de BRMO service ondersteuning voor het laden van BGT data in de vorm van BGT GML Light, zoals [aangeboden door PDOK](https://www.pdok.nl/nl/producten/pdok-downloads/download-basisregistratie-grootschalige-topografie)
De data komt beschikbaar in een apart aan te maken schema; de oorzaak hiervan zit in de gekozen versie van het geimplementeerde RSGB schema (voor BGT is gekozen om versie 3 te gaan gebruiken).

## laden
Er zijn drie manieren om BGT gml light bestanden in de staging te laden:

1.     laden van een bgt gml light zipfile via de web interface van de brmo service (**Bestand inladen**, optie "Bestand inladen van bestandssysteem server"), bestanden kunnen middels de webinterface van PDOK worden opgehaald[1] (kies de versie zonder plaatsbepalingspunten). Bestanden moeten met de hand in een directory op de server worden gezet.
1.     Als de server geen internet toegang heeft dan kan er ook een [[BGTLightDirectoryScanner]] worden ingeregeld om zipfiles met gml light uit een directory op de server in de staging database te laden. Op deze manier kan een set bestanden worden geladen.
1.     Als de server toegang tot internet (of in ieder geval de PDOK BGT download site) heeft dan kan er een Automatisch Proces van type [[BGTLightOphaalProces]] worden ingeregeld. Dit proces download de bestanden en zit ze klaar voor transformatie.
Er staat een [procedure beschreven](BGTLightOphaalProces#grid-ids-bepalen-met-qgis) hoe die id's te bepalen met behulp van QGIS, voor andere gis desktop pakketten kan dat op op soortgelijke manier.

**NB** de zipfiles dienen beschikbaar te blijven totdat ze getransformeerd zijn, in tegenstelling to de bericht georienteerde basisregistraties wordt deze data niet in de staging database gezet, er wordt alleen een laadproces record aangemaakt.

## transformeren
Nadat een set zipfiles is geladen in de staging omgeving kunnen deze middels de **Laadprocessen** pagina worden getransformeerd naar het RSGBBGT schema. Om te transformer wordt een aantal laadprocessen geselecteerd en vervolgens middels de knop "Selectie transformeren naar RSGB" of de knop "Selectie versneld transformeren naar RSGB (alleen stand)" getransformeerd.
De eerste van deze opties probeert een delete van de verouderde data te doen nadat een bestand is geladen; dit gaat middels een overlay analyse met de gecombineerde geometrie van de zojuist geladen data en gebruikt de verwerkingsdatum daarin als filter; dit is een vrij zware operatie. De "alleen stand" optie doet deze opruim actie niet (en is daardoor behoorlijk sneller), maar gaat uit van een lege database; mocht deze tegen een gevulde database worden uitgevoerd dan worden reeds bestaande objecten geupdated en worden nieuwe toegevoegd, maar wordt er niets verwijderd.