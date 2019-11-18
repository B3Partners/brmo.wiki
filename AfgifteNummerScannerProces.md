Met deze controle kan bepaald worden of de range van contract- of klantafgiftenummers voor een bepaald GDS2 contractnummer volledig is, dwz. geen ontbrekende nummers heeft.
Er wordt een keuzelijst aangeboden van beschikbare GDS2 contractnummers en de optie om klantafgiftenummers of contractafgiftenummers te controleren.

Voor dit proces kan een label (process ID) en een cron expressie worden opgegeven. Via een cron expressie kan de frequentie worden opgegeven. Zie: [[geplande taken configuratie]]

![configuratie overzicht afgiftenummer controle proces](AfgifteNummerScannerProces.png)

Het rapport van dit proces is bij het proces als log te lezen. Zoals voor de meeste automatische processen kan het log automatisch verstuurd worden via het [[MailRapportage]] worden verstuurd aan de beheerder.

Voor ontbrekende klantafgiftenummers kan een nieuwe ophaalpoging worden ingeregeld via het [[GDS2OphalenProces]] door een klantafgiftenummer range op te geven.

_Afgiftenummercontrole is beschikbaar vanaf versie 2.0.0_

_[[⇤ terug naar automatische processen overzicht|Automatische-processen]]_