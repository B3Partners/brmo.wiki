Automatische processen worden gebruikt om data op te halen, te laden en te verwerken in de BRMO. Hoewel "automatisch" impliceert dat een en ander vanzelf gaat dienen de processen aparte te worden ingeregeld. 

Automatische processen worden aangemaakt en beheerd vanuit de beheer interface, er is een apart tabblad met automatische processen. Om een nieuw proces aan te maken maak je een keuze uit de lijst en gebruik je vervolgens de "Nieuw" knop. Hierna kan/moet het proces verder worden geconfigureerd.

Alle processen kunnen (eenmalig) vanuit de GUI worden gestart dan wel via een [cron expressie](Geplande-taken-configuratie) worden ingepland.

In bepaalde situaties kan het zinvol zijn om meerdere geplande taken tegelijkertijd te kunnen laten lopen, eea. afhankelijk de capaciteit van de server en bandbreedte. Om meerdere simultane processen te starten is het nodig dat de context parameter `quartz.threadCount` te verhogen naar het aantal benodigde gelijktijdige jobs. Let daarbij op de [beschrijving](https://github.com/B3Partners/brmo/blob/523ee5a982a036453b235eb9cf36fe9e34bc1518/brmo-service/src/main/webapp/WEB-INF/web.xml#L43-L49) in de `web.xml` die bij deze parameter is opgenomen.

Zeer specifieke, incidentele beheer taken zoals datafixes en data beheer worden middels [[snelle updates]] en [[geavanceerde functies]] uitgevoerd.

## Beschikbare processen
In de BRMO zijn de volgende automatische processen beschikbaar:

### data laden
* [BAGDirectoryScanner](BAGDirectoryScanner)
* [BRKDirectoryScanner](BRKDirectoryScanner)
* [GDS2OphalenProces](GDS2OphalenProces)
* [BGTLightDirectoryScanner](BGTLightDirectoryScanner)
* [BGTLightOphaalProces](BGTLightOphaalProces)
* [WebMirrorBAGDirectoryScanner](WebMirrorBAGDirectoryScanner)
* [TopNLScannerProces](TopNLScannerProces)

### data verwerken
* [BerichtDoorsturenProces](BerichtDoorsturenProces)
* [BerichtTransformatieUitvoeren](BerichtTransformatieUitvoeren)
* [LaadprocesTransformatieUitvoeren](LaadprocesTransformatieUitvoeren)

### monitoring
* [MailRapportage](MailRapportage)
* [BerichtstatusRapport](BerichtstatusRapport)

### andere beheer taken
* [MaterializedViewRefresh](MaterializedViewRefresh)


