⚠️ **Deze versie is nog niet beschikbaar / aan deze versie wordt nog gewerkt** ⚠️

***

Upgrade de database schema's middels hieronder beschreven procedures, upgrade daarna de database drivers in de servlet
container en daarna de web applicatie(s).
Voor docker scenarios volstaat het upgraden van de database schema's en het
updaten (`pull`) en herstarten van de `latest` of upgrade en herstart van de container naar `6.0.0` tag.

### Release

**Release 6.0.0**: https://github.com/B3Partners/brmo/releases/tag/v6.0.0

**Volledig wijzigingsoverzicht**: https://github.com/B3Partners/brmo/compare/v5.0.2...v6.0.0

In deze versie is ondersteuning voor transformatie van laadprocessen verwijderd, zie: [BRMO-412](https://b3partners.atlassian.net/browse/BRMO-412)/[#2480](https://github.com/B3Partners/brmo/pull/2480)

In deze versie is een nieuwe Oracle JDBC driver toegevoegd, zie: [#2483](https://github.com/B3Partners/brmo/pull/2483). Bij upgrade dient de oude `ojdbc11` jar file verwijderd te worden en vervangen door de nieuwe `ojdbc17` jar file.



## Upgrade instructies database

### schema updates
De database schema's "staging", "rsgb", "bag", "brk" en "rsgbbgt" dienen bijgewerkt te worden met behulp van
onderstaande scripts om het database/schema versienummer bij te werken en een aantal aanpassingen door te voeren. 

**NB** Indien er maatwerk views zijn gemaakt of er "oude", niet meer ondersteunde views in de database zitten
dan moeten deze mogelijk ook aangepast en/of verwijderd en/of nieuw aangemaakt worden, dit is afhankelijk van de database engine.

Alle genoemde SQL scripts zijn ook beschikbaar in de download zip-file en de docker image.


### BAG schema 

#### upgrade scripts
- oracle:     https://github.com/B3Partners/brmo/blob/v6.0.0/datamodel/upgrade_scripts/5.0.2-6.0.0/oracle/bag.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v6.0.0/datamodel/upgrade_scripts/5.0.2-6.0.0/postgresql/bag.sql


### BRK schema 

#### upgrade scripts
- oracle:     https://github.com/B3Partners/brmo/blob/v6.0.0/datamodel/upgrade_scripts/5.0.2-6.0.0/oracle/brk.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v6.0.0/datamodel/upgrade_scripts/5.0.2-6.0.0/postgresql/brk.sql


### RSGB schema

#### upgrade scripts
- oracle:     https://github.com/B3Partners/brmo/blob/v6.0.0/datamodel/upgrade_scripts/5.0.2-6.0.0/oracle/rsgb.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v6.0.0/datamodel/upgrade_scripts/5.0.2-6.0.0/postgresql/rsgb.sql


### RSGBBGT schema

#### upgrade scripts
- oracle:     https://github.com/B3Partners/brmo/blob/v6.0.0/datamodel/upgrade_scripts/5.0.2-6.0.0/oracle/rsgbbgt.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v6.0.0/datamodel/upgrade_scripts/5.0.2-6.0.0/postgresql/rsgbbgt.sql


### STAGING schema

#### upgrade scripts
- oracle:     https://github.com/B3Partners/brmo/blob/v6.0.0/datamodel/upgrade_scripts/5.0.2-6.0.0/oracle/staging.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v6.0.0/datamodel/upgrade_scripts/5.0.2-6.0.0/postgresql/staging.sql


### TOPNL schema

#### upgrade scripts
- oracle:     geen updates
- postgresql: geen updates


***

_terug naar het [[upgrades overzicht|Upgrade Instructies]]_