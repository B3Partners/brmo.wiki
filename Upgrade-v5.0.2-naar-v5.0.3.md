⚠️ **Deze versie is nog niet beschikbaar / aan deze versie wordt nog gewerkt** ⚠️

***

Upgrade de database schema's middels hieronder beschreven procedures, upgrade daarna de database drivers in de servlet
container en daarna de web applicatie(s).
Voor docker scenarios volstaat het upgraden van de database schema's en het
updaten (`pull`) en herstarten van de `latest` of upgrade en herstart van de container naar `5.0.3` tag.

### Release

**Release 5.0.3**: https://github.com/B3Partners/brmo/releases/tag/v5.0.3

**Volledig wijzigingsoverzicht**: https://github.com/B3Partners/brmo/compare/v5.0.2...v5.0.3

In deze versie is onderteuning voor transformatie van laadprocessen verwijderd, zie: [BRMO-412](https://b3partners.atlassian.net/browse/BRMO-412)/[#2480](https://github.com/B3Partners/brmo/pull/2480)




## Upgrade instructies database

### schema updates
De database schema's "staging", "rsgb", "bag", "brk" en "rsgbbgt" dienen bijgewerkt te worden met behulp van
onderstaande scripts om het database/schema versienummer bij te werken en een aantal aanpassingen door te voeren. 

**NB** Indien er maatwerk views zijn gemaakt of er "oude", niet meer ondersteunde views in de database zitten
dan moeten deze mogelijk ook aangepast en/of verwijderd en/of nieuw aangemaakt worden, dit is afhankelijk van de database engine.

Alle genoemde SQL scripts zijn ook beschikbaar in de download zip-file en de docker image.


### BAG schema 

#### upgrade scripts
- oracle:     https://github.com/B3Partners/brmo/blob/v5.0.3/datamodel/upgrade_scripts/5.0.2-5.0.3/oracle/bag.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v5.0.3/datamodel/upgrade_scripts/5.0.2-5.0.3/postgresql/bag.sql


### BRK schema 

#### upgrade scripts
- oracle:     https://github.com/B3Partners/brmo/blob/v5.0.3/datamodel/upgrade_scripts/5.0.2-5.0.3/oracle/brk.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v5.0.3/datamodel/upgrade_scripts/5.0.2-5.0.3/postgresql/brk.sql


### RSGB schema

#### upgrade scripts
- oracle:     https://github.com/B3Partners/brmo/blob/v5.0.3/datamodel/upgrade_scripts/5.0.2-5.0.3/oracle/rsgb.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v5.0.3/datamodel/upgrade_scripts/5.0.2-5.0.3/postgresql/rsgb.sql


### RSGBBGT schema

#### upgrade scripts
- oracle:     https://github.com/B3Partners/brmo/blob/v5.0.3/datamodel/upgrade_scripts/5.0.2-5.0.3/oracle/rsgbbgt.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v5.0.3/datamodel/upgrade_scripts/5.0.2-5.0.3/postgresql/rsgbbgt.sql


### STAGING schema

#### upgrade scripts
- oracle:     https://github.com/B3Partners/brmo/blob/v5.0.3/datamodel/upgrade_scripts/5.0.2-5.0.3/oracle/staging.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v5.0.3/datamodel/upgrade_scripts/5.0.2-5.0.3/postgresql/staging.sql


### TOPNL schema

#### upgrade scripts
- oracle:     geen updates
- postgresql: geen updates


***

_terug naar het [[upgrades overzicht|Upgrade Instructies]]_