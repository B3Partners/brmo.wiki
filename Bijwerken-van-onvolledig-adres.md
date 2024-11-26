**Verwijderd in versie 5.0.0**


***

Werkt de kolom `lo_loc__omschr` in tabel `kad_onrrnd_zk` bij met een extra/onvolledig adres (voor gevallen waar de BAG koppeling ontbreekt) door een deel van de BRK berichten opnieuw te verwerken. 

Het is mogelijk dat er zowel een bagadres als 1 of meer gba en/of imkad adressen in een bericht voorkomen; in dat geval vullen we `lo_loc__omschr` met het eerste niet-bagadres dat we tegenkomen en wordt daar aangeplakt dat er " (x meer adressen)" zijn, het bagadres wordt dan ook verwerkt natuurlijk.

_beschikbaar vanaf versie [1.4.2](https://github.com/B3Partners/brmo/releases/tag/v1.4.2), verwijderd in versie 5.0.0_

terug naar [[Snelle updates]]
