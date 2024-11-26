
**Verwijderd in versie 5.0.0**


***

Met deze functie worden BRK berichten met status ARCHIVE uit de staging database verwijderd. Het gevolg hiervan is dat mutaties als stand (nieuw object) worden verwerkt; dat betekent oa. dat oude RSGB records mogelijk niet correct worden bijgewerkt/verwijderd of gearchiveerd omdat er geen historische berichten meer zijn (de brmo-service gebruikt de berichten uit de staging database om de historische situatie te bepalen)

_beschikbaar vanaf versie [1.3.2](https://github.com/B3Partners/brmo/releases/tag/brmo-1.3.2), verwijderd in versie 5.0.0_

terug naar [[Geavanceerde functies]]