Met het KVK Mutatieservice Proces kunnen berichten uit de KVK Mutatieservice worden opgehaald. Het ophalen van de
berichten gebeurt via de KVK Mutatieservice API en de inschrijvingsnummers worden opgeslagen in de database van de BRMO-service. De nHR berichten kunnen middels het reguliere NHR ophalen
proces opgehaald. Dit proces kan worden gebruikt om periodiek de laatste mutaties van inschrijvingen op te halen en deze
te verwerken in de BRMO-database.

Om de KVK Mutatieservice te benaderen zijn een geldige KVK `API key` en een `AbonnementID` nodig. (Zie verder [KVK Mutatieservice](https://developers.kvk.nl/nl/documentation/mutatieservice-api))

Voor dit proces kan een label (process ID) en een cron expressie worden opgegeven. Via een cron expressie kan de
frequentie worden opgegeven, zie: [[Geplande taken configuratie]]

Het is mogelijk om berichten van een bepaalde periode op te halen; er kan een `datum vanaf` en een `datum tot en met`
worden ingevuld. Indien de waarde `nu` wordt gebruikt voor `datum tot en met` dan is dat het tijdstip dat de job gestart
wordt. Tevens is het mogelijk om van een aantal voorgaande dagen (maximaal 3) berichten op te halen; hiertoe wordt de
waarde `-1`, `-2` of `-3` gebruikt om het aantal voorafgaande dagen aan te geven.

![configuratie overzicht KVK Mutatieservice proces](KVKMutatieserviceProces.png)

_[[⇤ terug naar automatische processen overzicht|Automatische-processen]]_