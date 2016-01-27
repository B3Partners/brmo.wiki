De BRMO is geoptimaliseerd om zo snel mogelijk mutatie berichten te transformeren naar de RSGB database. Hierbij wordt in batches gewerkt en database-statements worden zo mogelijk hergebruikt. Connecties en statements worden pas afgesloten nadat, mogelijk 1000-den, berichten zijn verwerkt. 

Regelmatig, ca. elke 50-100 statement, wordt de transactie gecommit (of eventueel een rollback). Normaal gesproken hoort de database dan de cursors vrij te geven. In sommige gevallen (drivers) gebeurt dit ook, maar te veel Oracle installaties hebben hier problemen. Dan blijft het aantal cursors voortdurend oplopen en weigert de database verder werking.

De standaard installatie van Oracle heeft slechts een beperkt aantal cursors. Dit maximum moet opgehoogd worden naar een waarden van ca. 3000. Hiernaast wordt de verbinding na elke batch berichten geforceerd gesloten en weer opgebouwd. Dit vertraagt helaas het proces enigzins, maar dit is onvermijdelijk bij Oracle.

PostgreSQL en MS SQL server hebben voor zover bekend hier geen last van.