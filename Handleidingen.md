## ontsluiting van de data

Onlangs zijn nieuwe views gemaakt voor de ontsluiting van de data. Het doel van deze views is om de complexiteit van het onderliggende RSGB-model te verbergen. Het RSGB model is complex qua tabellenstructuur en bevat veel attributen die nooit door de basisregistraties worden gevuld. Deze nieuwe views maken de data inzichtelijker door een eenvoudige structuur en het bieden van attributen die op zijn minst soms gevuld zijn.

U vindt een globale beschrijving van de views [hier](https://github.com/B3Partners/brmo/wiki/basisviews_v2), een SQL definitie vindt u [hier](https://github.com/B3Partners/brmo/wiki/view_v2_definities) en de views zijn opgenomen in de 1.6 release van de BRMO.

## processen en configuratie in de brmo-service

* [[Automatische processen]] voor reguliere, geautomatiseerde processen zoals het laden en verwerken van berichten
* [[Controle module]] om afgiftelijsten van Kadaster te vergelijken met de laadprocessen in de staging database
* [[Snelle updates]] voor het uitvoeren van data fixes
* [[Geavanceerde-functies]] voor het uitvoeren van archivering acties en datafixes
* [BRMO Commandline interface](Commandline-interface) voor het gescript uitvoeren van een beperkt aantal taken
* ~~[BRMO SOAP service handleiding](BRMO-SOAP-handleiding) biedt een soap bevraging interface voor bijvoorbeeld een ESB~~ (verwijderd in versie 4.0.0)
* [BRMO proxyservice](brmo-proxyservice) voor het doorsturen of ontvangen van berichten in een DMZ
