## kadastrale percelen
Een aantal ruimtelijke controles die uitgevoerd kunnen worden op de kadastrale percelen in de RSGB database. 
**NB** in deze voorbeelden gaan we uit van een Oracle versie van het RSGB schema.

* [[geometrie check|Kwaliteits controle kadastrale kaart (Oracle)#geometrie check]]
* [[consistentie check|Kwaliteits controle kadastrale kaart (Oracle)#consistentie check]]
* [[overlap controle|Kwaliteits controle kadastrale kaart (Oracle)#overlap controle]]
* [[gaten controle|Kwaliteits controle kadastrale kaart (Oracle)#gaten controle]]

Resultaten lijstjes uit onderstaande queries kunnen in bijvoorbeeld QGIS worden gevisualiseerd met een filter op de attribuutlijst:

Bijvoorbeeld:
```
     "sc_kad_identif" in (
         16250196370000,
         16250196470000,
         16250198170000,
         16250219470000,
         16250285670000,
         16250295870000,
         16250295970000,
         16250316670000,
         16250348070000,
         16250354770000,
         16250383670000,
         16250383770000 )
```

![percelen geselecteerd, rakend aan ontbrekend perceel](geselecteerde_percelen_om_ontbrekend_perceel.png)

### geometrie check
```sql
-- ongeldige percelen opzoeken mbv. VALIDATE_GEOMETRY_WITH_CONTEXT
-- zie: https://docs.oracle.com/cd/A97630_01/appdev.920/a96630/sdo_objgeom.htm#BGHFDDBF
-- de lijst bevat de perceel identifyer en de oracle error code, bijvoorbeeld '13028' welke een ongeldige GTYPE aangeeft
-- en '13349' een self intersect (binnen de gehanteerde tolerantie)
SELECT 
    p.sc_kad_identif, 
    -- NB '0.0005' is de nauwkeurigheid tolerantie in meter
    SDO_GEOM.VALIDATE_GEOMETRY_WITH_CONTEXT(p.begrenzing_perceel,0.0005) AS "reden / Oracle error" 
FROM kad_perceel p
WHERE 
    SDO_GEOM.VALIDATE_GEOMETRY_WITH_CONTEXT(p.begrenzing_perceel,0.0005) != 'TRUE';
```

### consistentie check
```sql
-- test of de punt geometrie van een perceel binnen de vlak geometrie valt
SELECT
    sc_kad_identif
FROM
    kad_perceel 
WHERE 
    -- NB '0.0005' is de nauwkeurigheid tolerantie in meter
    SDO_GEOM.RELATE(plaatscoordinaten_perceel,'CONTAINS', begrenzing_perceel, 0.0005) = 'FALSE';
```

### overlap controle
In de kadastrale kaart mogen geen overlappen voorkomen; de meest interessante resultaten zijn de significante overlappen.
```sql
-- zoek overlappende percelen
-- NB niet getest, mislukt iig als er ongeldige geometrieën zijn
--
SELECT a.sc_kad_identif ,
  b.sc_kad_identif AS "overlapt met",
  -- NB '0.0005' is de nauwkeurigheid tolerantie in meter
  SDO_GEOM.SDO_AREA(
    SDO_GEOM.SDO_INTERSECTION(
       a.begrenzing_perceel, b.begrenzing_perceel, 0.0005
    ), 
    0.0005, 'unit=SQ_M'
  ) AS "opp"
FROM 
  kad_perceel a
INNER JOIN kad_perceel b
ON a.sc_kad_identif < b.sc_kad_identif
AND SDO_GEOM.SDO_INTERSECTION(
  a.begrenzing_perceel, b.begrenzing_perceel,0.0005
) IS NOT NULL
AND SDO_GEOM.SDO_AREA(
  SDO_GEOM.SDO_INTERSECTION(
    a.begrenzing_perceel, b.begrenzing_perceel, 0.0005
  ), 0.0005, 'unit=SQ_M'
) > 0;

```

### gaten controle
Binnen het leveringsgebied mogen geen gaten in de kadastrale kaart voorkomen.
```sql
-- zoek percelen die raken aan een gat in de kaart

-- TODO

```