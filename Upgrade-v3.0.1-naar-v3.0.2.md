**Deze versie is nog niet beschikbaar / aan deze versie wordt nog gewerkt**

***


Upgrade de database schema's middels hieronder beschreven procedures, upgrade daarna de database drivers in de servlet container en daarna de web applicatie(s). Voor docker scenarios volstaat het upgraden van de database schema's en het updaten (`pull`) en herstarten van de `latest` of upgrade en herstart van de container naar `3.0.1` tag.


### Release

**Release 3.0.2**: https://github.com/B3Partners/brmo/releases/tag/v3.0.2

**Volledig wijzigingsoverzicht**: https://github.com/B3Partners/brmo/compare/v3.0.1...v3.0.2


## Upgrade instructies database

### PostgreSQL bump
Voor `docker compose` instanties die de compose file van 3.0.1 of eerder gebruiken dient de database middels een dump (van de oude versie)/restore (in de nieuwe versie) te worden geüpgraded omdat de major versie van PostgreSQL is verhoogd van 15 naar 16 (https://github.com/B3Partners/brmo/pull/1893).

### schema updates
De database schema's "staging", "rsgb", "bag", "brk" en "rsgbbgt" dienen bijgewerkt te worden met behulp van onderstaande scripts om het database/schema versienummer bij te werken en een aantal aanpassingen door te voeren. 

**NB** Indien er maatwerk views zijn gemaakt of er "oude", niet meer ondersteunde views in de database zitten dan moeten deze mogelijk ook aangepast en/of verwijderd en/of nieuw aangemaakt worden, dit is afhankelijk van de database engine.

Alle genoemde SQL scripts zijn ook beschikbaar in de download zip-file.


### BAG schema 

#### upgrade scripts
- oracle: https://github.com/B3Partners/brmo/blob/v3.0.2/datamodel/upgrade_scripts/3.0.1-3.0.2/oracle/bag.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v3.0.2/datamodel/upgrade_scripts/3.0.1-3.0.2/postgresql/bag.sql


### BRK schema 

#### upgrade scripts
- oracle: https://github.com/B3Partners/brmo/blob/v3.0.2/datamodel/upgrade_scripts/3.0.1-3.0.2/oracle/brk.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v3.0.2/datamodel/upgrade_scripts/3.0.1-3.0.2/postgresql/brk.sql


### RSGB schema

#### upgrade scripts
- oracle: https://github.com/B3Partners/brmo/blob/v3.0.2/datamodel/upgrade_scripts/3.0.1-3.0.2/oracle/rsgb.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v3.0.2/datamodel/upgrade_scripts/3.0.1-3.0.2/postgresql/rsgb.sql


### RSGBBGT schema

#### upgrade scripts
- oracle: https://github.com/B3Partners/brmo/blob/v3.0.2/datamodel/upgrade_scripts/3.0.1-3.0.2/oracle/rsgbbgt.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v3.0.2/datamodel/upgrade_scripts/3.0.1-3.0.2/postgresql/rsgbbgt.sql


### STAGING schema

#### upgrade scripts
- oracle: https://github.com/B3Partners/brmo/blob/v3.0.2/datamodel/upgrade_scripts/3.0.1-3.0.2/oracle/staging.sql
- postgresql: https://github.com/B3Partners/brmo/blob/v3.0.2/datamodel/upgrade_scripts/3.0.1-3.0.2/postgresql/staging.sql


### TOPNL schema

#### upgrade scripts
- oracle: geen updates
- postgresql: geen updates


***

_terug naar het [[upgrades overzicht|Upgrade Instructies]]_

