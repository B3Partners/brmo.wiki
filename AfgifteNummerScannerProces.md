Met deze controle kan bepaald worden of de range van contract- of klantafgiftenummers voor een bepaald GDS2 contractnummer volledig is, dwz. geen ontbrekende nummers heeft. NB Klantafgiftenummers zijn niet productgebonden, als er BAG en BRK worden opgehaald van GDS2 dan kunnen die in dezelfde nummerreeks zitten, eea afhankelijk van de afgesloten leveringscontracten met Kadaster.

![configuratie overzicht afgiftenummer controle proces](AfgifteNummerScannerProces.png)

Er wordt een keuzelijst aangeboden van beschikbare GDS2 contractnummers en de optie om klantafgiftenummers of contractafgiftenummers te controleren. Er is een optie om voor ontbrekende contract- of klantafgiftenummers een laadproces toe te voegen aan de laadproces tabel, deze hebben de status "STAGING_MISSING" en de soort "onbekend"; in de samenvatting (log) van zo'n toegevoegd laadproces is te zien waarom dit proces er is gekomen

Voor dit proces kan een label (process ID) en een cron expressie worden opgegeven. Via een cron expressie kan de frequentie worden opgegeven. Zie: [[Geplande taken configuratie]]

Het rapport van dit proces is bij het proces als log te lezen. Zoals voor de meeste automatische processen kan het log automatisch verstuurd worden via het [[MailRapportage]] proces aan de beheerder.

Voor ontbrekende klantafgiftenummers kan een nieuwe ophaalpoging worden ingeregeld via het [[GDS2OphalenProces]] door een klantafgiftenummer range op te geven.

_Afgiftenummercontrole is beschikbaar vanaf versie 2.0.0_

_[[⇤ terug naar automatische processen overzicht|Automatische-processen]]_
