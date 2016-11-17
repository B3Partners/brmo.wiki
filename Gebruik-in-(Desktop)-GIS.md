## QGIS


## ArcGIS
Arcgis kan alleen omgaan met tabellen en views waarin een unieke rij-identifier van type integer aanwezig is en welke een enkele geometrie kolom hebben, hiertoe is in een aantal views een [ObjecID kolom toegevoegd](https://github.com/B3Partners/brmo/pull/229) welke met een gegenereerde waarde (rij nummer) wordt gevuld.
Om eea. ook een beetje snel te laten werken is er ([voor Oracle](https://github.com/B3Partners/brmo/blob/master/datamodel/utility_scripts/oracle/800_arcgis_materialized_views.sql)) een script beschikbaar om materialized versies te maken van de betreffende views.