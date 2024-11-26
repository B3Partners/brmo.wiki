**Verwijderd in versie 5.0.0**


***

Met deze procedure wordt de kolom `ingangsdatum_recht` in de tabel `zak_recht` gevuld met een datum uit de BRK-berichten. Tevens worden de `db_xml` gegevens van alle (RSGB_OK) BRK-berichten in de `bericht` tabel van de staging database bijgewerkt, zodat zakelijk rechten correct gearchiveerd kunnen worden in de RSGB database. 

_Dit is een langdurig proces omdat alle berichten opnieuw verwerkt moeten worden in de staging database._

_beschikbaar vanaf versie [2.0.0](https://github.com/B3Partners/brmo/releases/tag/v2.0.0) (zie ook: [#707](https://github.com/B3Partners/brmo/pull/707)), verwijderd in versie 5.0.0_

terug naar [[Snelle updates]]