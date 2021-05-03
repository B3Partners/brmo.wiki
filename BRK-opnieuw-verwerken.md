is soms zinvol als er veel updates gedaan moeten worden of om nieuwe archief tabellen te vullen.

- alle BRK berichten op `STAGING_OK` zetten
- BRK data uit RSGB database verwijderen mbv. 204_truncate_brk_tables.sql [oracle](https://github.com/B3Partners/brmo/blob/master/datamodel/utility_scripts/oracle/204_truncate_brk_tables.sql) / [postgresql](https://github.com/B3Partners/brmo/blob/master/datamodel/utility_scripts/postgresql/204_truncate_brk_tables.sql)
- alle stand berichten transformeren
- alle mutatie berichten transformeren

Opletten voor [[Dubbele verwijderberichten (BRK)]]