Automatische processen worden gebruikt om data op te halen, te laden en te verwerken in de BRMO. Hoewel "automatisch" impliceert dat een en ander vanzelf gaat dienen de processen aparte te worden ingeregeld. 

Alle processen kunnen (eenmalig) vanuit de GUI worden gestart dan wel via een [cron expressie](Geplande-taken-configuratie) worden ingepland.

In de BRMO zijn de volgende automatische processen beschikbaar:

## data laden
* [BAGDirectoryScanner](BAGDirectoryScanner)
* [BRKDirectoryScanner](BRKDirectoryScanner)
* [GDS2OphalenProces](GDS2OphalenProces)
* [BGTLightDirectoryScanner](BGTLightDirectoryScanner)
* [BGTLightOphaalProces](BGTLightOphaalProces)
* [WebMirrorBAGDirectoryScanner](WebMirrorBAGDirectoryScanner)
* [TopNLScannerProces](TopNLScannerProces)

## data verwerken
* [BerichtDoorsturenProces](BerichtDoorsturenProces)
* [BerichtTransformatieUitvoeren](BerichtTransformatieUitvoeren)
* [LaadprocesTransformatieUitvoeren](LaadprocesTransformatieUitvoeren)

## monitoring
* [MailRapportage](MailRapportage)
* [BerichtstatusRapport](BerichtstatusRapport)

## andere beheer taken
* [MaterializedViewRefresh](MaterializedViewRefresh)

Zeer specifieke, incidentele beheer taken zoals datafixes en data beheer worden middels [[snelle updates]] en [[geavanceerde functies]] uitgevoerd.

