Het BerichtTransformatieUitvoeren proces transformeert alle beschikbare berichten in de staging database naar de rsgb database.

Voor dit proces kan een label (process ID) en een cron expressie worden opgegeven. Via een cron expressie kan de frequentie worden opgegeven, zie: [[Geplande taken configuratie]]

Indien de optie "Blokkeer automatische transformatie bij ontbrekende afgiftenummers" is aangevinkt wordt automatisch transformeren geblokkeerd als een [AfgifteNummerScannerProces](AfgifteNummerScannerProces) heeft geconstateerd dat er afgiftenummers ontbreken (bij handmatig starten wordt deze optie genegeerd!).

![configuratie overzicht bericht transformatie proces](BerichtTransformatieUitvoeren1.png)

_[[⇤ terug naar automatische processen overzicht|Automatische-processen]]_
