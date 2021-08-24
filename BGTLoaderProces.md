Het BGTLoader proces wordt gebruikt om BGT CityGML in de BGT database te laden. De eerste keer dat het proces draait zal het een stand ophalen en laden, volgende keren dat het proces gestart wordt zal het mutaties ophalen en laden.


## Configuratie
Bij het aanmaken van een nieuw BGTLoaderProces in de BRMO kunnen een aantal opties worden ingevuld/aangevinkt.
De default configuratie zal de BGT van heel Nederland laden, om een kleiner gebied te laden dient een gebied in WKT formaat te worden aangegeven.

Er kan een beperkte set van BGT object typen worden geladen, de default optie is `all` en zal alle objecttypen behalve de `plaatsbepalingspunten` laden.

Bij verstek worden alleen actuele objecten in de database geladen, als historische (vervallen) objecten gewenst zijn kan het vakje "Historische Objecten opnemen" aangevinkt worden. (NB deze komen in dezelfde tabel terecht, voor weergave in een kaart zal er dus mogelijk gefilterd moeten worden).

Het is mogelijk om bogen in de BGT data om te zetten naar gesegmenteerde lijnen, ten behoeve van bepaalde GIS pakketten die geen bogen ondersteunen.

![configuratie overzicht BGT Loader proces](BGTLoaderProces.png)

Verder kunnen (optioneel) een label en een [cron expressie](Geplande-taken-configuratie) worden gegeven.

## Meer opties

Uitgebreidere opties mbt laden van BGT zijn beschikbaar in de [commandline tool](https://github.com/B3Partners/brmo/blob/master/bgt-loader/README.md)

_beschikbaar vanaf versie 2.1.0_

_[[⇤ terug naar automatische processen overzicht|Automatische-processen]]_

