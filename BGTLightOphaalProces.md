Het BGTLightOphaalProces proces wordt gebruikt om [BGT GML Light downloads](https://www.pdok.nl/nl/producten/pdok-downloads/download-basisregistratie-grootschalige-topografie) te downloaden naar een directory op het bestandsysteem en in de staging database te laden.


## Configuratie
Bij het aanmaken van een nieuw BGTLightOphaalProces proces in de BRMO dient de archief directory te worden ingevuld, tevens is een lijst van grid ids van aggregatie nivo 0 nodig. Verder kunnen (optioneel) een label en een [cron expressie](Geplande-taken-configuratie) worden gegeven.

## Grid ids bepalen
TODO, voor een hint zie: https://github.com/B3Partners/brmo/blob/master/bgt-gml-loader/src/test/resources/nederlandmultizip/README.md en 