⚠️ **Deze versie is nog niet beschikbaar / aan deze versie wordt nog gewerkt** ⚠️

***

Upgrade de database schema's middels hieronder beschreven procedures, upgrade daarna de database drivers in de servlet
container en daarna de web applicatie(s).
Voor docker scenarios volstaat het upgraden van de database schema's en het
updaten (`pull`) en herstarten van de `latest` of upgrade en herstart van de container naar `6.0.1` tag.

### Release

**Release 6.0.1**: https://github.com/B3Partners/brmo/releases/tag/v6.0.1

**Volledig wijzigingsoverzicht**: https://github.com/B3Partners/brmo/compare/v6.0.0...v6.0.1

In deze versie is een andere manier om het BAG geografisch filter toe te passen op openbareruimte geimplementeerd (zie: [BRMO-420](https://b3partners.atlassian.net/browse/BRMO-412)/[#2516](https://github.com/B3Partners/brmo/pull/2516)). Als er eerder al een geografisch filter is toegepast op de BAG dan dient de (of een nieuwe) stand opnieuw geladen te worden en alle mutaties opnieuw toegepast aangezien er nu minder openbare ruimten verwijderd worden (het is niet mogelijk verwijderde data te verwijderen) 


## Upgrade instructies servlet container


## Upgrade docker deployment



## Upgrade instructies database

### schema updates
De database schema's "staging", "rsgb", "bag", "brk" en "rsgbbgt" dienen bijgewerkt te worden met behulp van
onderstaande scripts om het database/schema versienummer bij te werken en een aantal aanpassingen door te voeren.

**NB** Indien er maatwerk views zijn gemaakt of er "oude", niet meer ondersteunde views in de database zitten
dan moeten deze mogelijk ook aangepast en/of verwijderd en/of nieuw aangemaakt worden, dit is afhankelijk van de database engine.

Alle genoemde SQL scripts zijn ook beschikbaar in de download zip-file en de docker image.


### BAG schema 

#### upgrade scripts
- oracle:     https://github.com/B3Partners/brmo/blob/v6.0.1/datamodel/upgrade_scripts/6.0.0-6.0.1/oracle/bag.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v6.0.1/datamodel/upgrade_scripts/6.0.0-6.0.1/postgresql/bag.sql


### BRK schema 

#### upgrade scripts
- oracle:     https://github.com/B3Partners/brmo/blob/v6.0.1/datamodel/upgrade_scripts/6.0.0-6.0.1/oracle/brk.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v6.0.1/datamodel/upgrade_scripts/6.0.0-6.0.1/postgresql/brk.sql


### RSGB schema

#### upgrade scripts
- oracle:     https://github.com/B3Partners/brmo/blob/v6.0.1/datamodel/upgrade_scripts/6.0.0-6.0.1/oracle/rsgb.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v6.0.1/datamodel/upgrade_scripts/6.0.0-6.0.1/postgresql/rsgb.sql


### RSGBBGT schema

#### upgrade scripts
- oracle:     https://github.com/B3Partners/brmo/blob/v6.0.1/datamodel/upgrade_scripts/6.0.0-6.0.1/oracle/rsgbbgt.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v6.0.1/datamodel/upgrade_scripts/6.0.0-6.0.1/postgresql/rsgbbgt.sql


### STAGING schema

#### upgrade scripts
- oracle:     https://github.com/B3Partners/brmo/blob/v6.0.1/datamodel/upgrade_scripts/6.0.0-6.0.1/oracle/staging.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v6.0.1/datamodel/upgrade_scripts/6.0.0-6.0.1/postgresql/staging.sql


***

_terug naar het [[upgrades overzicht|Upgrade Instructies]]_