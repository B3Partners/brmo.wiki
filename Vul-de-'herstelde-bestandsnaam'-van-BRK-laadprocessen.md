Met deze functie kan de "herstelde bestandsnaam" van BRK laadprocessen worden gevuld (voor zover die processen betrekking hebben op mutatieberichten).

Voor deze functie is het van belang dat in de **bericht** tabel van de staging database de kolommen "br_xml" (en voor zgn. verwijderberichten de kolom "br_origineel_xml") zijn gevuld. Op basis van deze gegevens wordt de originele bestandsnaam gereconstrueerd.

zie: issues [#688](https://github.com/B3Partners/brmo/issues/688)

_beschikbaar vanaf versie 2.0.0_

terug naar [[Geavanceerde functies]]