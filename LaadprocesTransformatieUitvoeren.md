**Verwijderd in versie 6.0.0** zonder vervanging

***

Het LaadprocesTransformatieUitvoeren proces kan gebruikt worden om niet-bericht-georienteerde registraties 
welke alleen als laadprocessen in de staging voorkomen te transformeren. Dit automatische proces transformeert alle laadprocessen van een gekozen soort welke status `STAGING_OK` hebben. Een voorbeeld hiervan zijn de `bgtlight` of `topnl` laadprocessen welke via het [[BGTLightOphaalProces]] of [[TopNLScannerProces]] zijn geladen.

## Configuratie
Bij het aanmaken van een nieuw LaadprocesTransformatieUitvoeren proces dient een keuze gemaakt 
te worden voor een soort laadproces, bijvoorbeeld `bgtlight`. Er kan gekozen worden om de laadprocessen 
versneld, dwz. als stand, te verwerken.

Verder kunnen (optioneel) een label en een [cron expressie](Geplande-taken-configuratie) worden gegeven.

![configuratie overzicht Laadprocessen transformatie proces](LaadprocesTransformatieUitvoeren.png)

_beschikbaar vanaf versie 1.3.6_ _(TopNL processen vanaf 1.4.6), verwijderd in versie 6.0.0_


_[[⇤ terug naar automatische processen overzicht|Automatische-processen]]_