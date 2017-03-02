Met het GDS2OphalenProces proces kunnen BRK mutaties worden opgehaald van het GDS2 koppelvlak van kadaster. Hiertoe dienen het publieke en private deel van het PKIOverheid certificaat worden opgegeven, zodat de verbinding met het Kadaster opgezet kan worden. Een contractnummer maakt het mogelijk meerdere contracten in aparte processen te definieren.

Voor dit proces kan een label (process ID) en een cron expressie te worden opgegeven. Via een cron expressie kan de periodiciteit worden opgegeven, zie: [[geplande taken configuratie]]

Het is mogelijk om berichten van een bepaalde periode op te halen; er kan een `datum vanaf` en een `datum tot` worden ingevuld. Indien de waarde `nu` wordt gebruik voor `datum tot` dan is dat het tijdstip dat de job gestart wordt. Tevens is het mogelijk om van een aantal voorgaande dagen (maximaal 3) bericht op te halen; hiertoe wordt de waarde `-1`, `-2` of `-3` gebruikt om het aantal voorafgaande dagen aan te geven. **NB** `datum tot` is tot middernacht van de ingevulde datum, effectief dus "tot en met"

![configuratie overzicht GDS2 Ophalen proces](GDS2OphalenProces.png)


Dit proces heeft als extra functie dat de opgehaalde berichten ook nog bij een ander endpoint kunnen worden afgeleverd, bijvoorbeeld een eigen ESB. Dit afleveringsendpoint moet dan ingevuld worden. zie ook: [[BerichtDoorsturenProces]]

zie ook: [certificaten converteren](SSL-Certificaten-converteren)


_[[⇤ terug naar automatische processen overzicht|Automatische-processen]]_