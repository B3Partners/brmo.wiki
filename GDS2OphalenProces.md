**Vanaf versie 4.0.0 is het niet langer mogelijk om BAG op te halen**

***

Met het GDS2OphalenProces proces kunnen BRK en BAG mutaties worden opgehaald van het [GDS2 koppelvlak van Kadaster](https://www.kadaster.nl/schemas). Hiertoe dienen het publieke en private deel van het PKIOverheid certificaat worden opgegeven, zodat de verbinding met het Kadaster opgezet kan worden. Een contractnummer maakt het mogelijk meerdere contracten in aparte processen te definiëren. Met het artikelnummer kunnen alleen bepaalde artikelnummers (bijvoorbeeld maandelijkse BAG Extract updates) opgehaald worden. Dagelijkse BAG mutaties moeten opgehaald worden met artikelnummer 2516.

Voor dit proces kan een label (process ID) en een cron expressie worden opgegeven. Via een cron expressie kan de frequentie worden opgegeven, zie: [[Geplande taken configuratie]]

Het is mogelijk om berichten van een bepaalde periode op te halen; er kan een `datum vanaf` en een `datum tot en met` worden ingevuld. Indien de waarde `nu` wordt gebruikt voor `datum tot en met` dan is dat het tijdstip dat de job gestart wordt. Tevens is het mogelijk om van een aantal voorgaande dagen (maximaal 3) berichten op te halen; hiertoe wordt de waarde `-1`, `-2` of `-3` gebruikt om het aantal voorafgaande dagen aan te geven. **NB** `datum tot en met` is tot middernacht van de ingevulde datum

Het is mogelijk om berichten met bepaalde klantafgiftenummers op te halen; er kan een `vanaf` en optioneel een `tot en met` klantafgiftenummer worden opgegeven. Het "Hoogste klantafgiftenummer" op het formulier wordt bijgewerkt na het uitvoeren van het proces, het is dus het laatst opgehaalde "hoogste klantafgiftenummer".

**NB** Het is niet mogelijk om zowel een periode en een klantafgiftenummer range te gebruiken als selectie criteria, dit wordt niet ondersteund door Kadaster.

![configuratie overzicht GDS2 Ophalen proces](GDS2OphalenProces.png)


Dit proces heeft als extra functie dat de opgehaalde (BRK) berichten ook nog bij een ander endpoint kunnen worden afgeleverd, bijvoorbeeld een eigen ESB. Dit afleveringsendpoint moet dan ingevuld worden. Voor BAG kan dit niet direct vanwege de structuur van de downloads. zie ook: [[BerichtDoorsturenProces]]. 

zie ook: 

* [certificaten converteren](SSL-Certificaten-converteren)
* [BAG Levertermijnen](BAG-levertermijnen.pdf)

_BAG Extract download is beschikbaar vanaf versie 1.4.5_

_Klantafgiftenummer selectie is beschikbaar vanaf versie 2.0.0_

_BAG ophalen is niet langer mogelijk vanaf versie 4.0.0_

_[[⇤ terug naar automatische processen overzicht|Automatische-processen]]_
