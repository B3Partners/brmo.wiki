## kadastrale percelen
Een aantal ruimtelijke controles die uitgevoerd kunnen worden op de kadastrale percelen in de RSGB database. 
**NB** in deze voorbeelden gaan we uit van een MS SQl Server versie van het RSGB schema.

  * [[geometrie check|Kwaliteits controle kadastrale kaart (MSSQL)#geometrie check]]
  * [[consistentie check|Kwaliteits controle kadastrale kaart (MSSQL)#consistentie check]]
  * [[overlap controle|Kwaliteits controle kadastrale kaart (MSSQL)#overlap controle]]
  * [[gaten controle|Kwaliteits controle kadastrale kaart (MSSQL)#gaten controle]]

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
-- TODO

```

### consistentie check
```sql
-- test of de punt geometrie van een perceel binnen de vlak geometrie valt

-- TODO

```

### overlap controle
In de kadastrale kaart mogen geen overlappen voorkomen; de meest interessante resultaten zijn de significante overlappen.
```sql
-- zoek overlappende percelen, sorteer op overlappende oppervlakte

-- TODO

```


### gaten controle
Binnen het leveringsgebied mogen geen gaten in de kadastrale kaart voorkomen.
```sql
-- zoek percelen die raken aan een gat in de kaart

-- TODO

```