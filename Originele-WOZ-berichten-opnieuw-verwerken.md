Verwerkt (laadt) alle ontvangen WOZ berichten opnieuw.

### backup
**Maak voorafgaand aan onderstaande procedure eerst een volledige backup van `staging` en `rsgb` database aan**

### stop de brmo-service
Voor de de manipulaties in de database dient de brmo-service gestopt te worden, dit zorgt er ook voor dat er geen nieuwe berichten ontvangen kunnen worden.


### Ruim de woz gegevens op
Ruim de woz gegevens op uit de rsgb met de volgende statements

```sql
delete
from
	brondocument
where
	tabel in ('woz_obj',
                'woz_deelobj',
                'woz_waarde',
                'woz_omvat',
                'woz_belang',
                'woz_deelobj_archief',
                'woz_obj_archief',
                'woz_waarde_archief');

delete
from
	herkomst_metadata
where
	waarde like 'WOZ%';

truncate
	table locaand_adres cascade;

truncate
	table locaand_openb_rmte cascade;

truncate
	table woz_waarde_archief cascade;

truncate
	table woz_obj_archief cascade;

truncate
	table woz_deelobj_archief cascade;

truncate
	table woz_belang cascade;

truncate
	table woz_omvat cascade;

truncate
	table woz_waarde cascade;

truncate
	table woz_deelobj cascade;

truncate
	table woz_obj cascade;

delete
from
	ingeschr_niet_nat_prs
where
	sc_identif like 'WOZ%';

delete
from
	niet_nat_prs
where
	sc_identif like 'WOZ%';

delete
from
	ander_nat_prs
where
	sc_identif like 'WOZ%';

delete
from
	niet_ingezetene
where
	sc_identif like 'WOZ%';

delete
from
	ingeschr_nat_prs
where
	sc_identif like 'WOZ%';

delete
from
	nat_prs
where
	sc_identif like 'WOZ%';

delete
from
	prs
where
	sc_identif like 'WOZ%';

delete
from
	subject
where
	identif like 'WOZ%';

delete
from
	vestg_naam
where
	fk_ves_sc_identif like 'WOZ%';

delete
from
	vestg
where
	sc_identif like 'WOZ%';

vacuum (full,verbose,truncate);

```

### Maak de backup bericht tabel aan
```sql
DROP TABLE IF EXISTS eerder_geladen_woz;
CREATE TABLE eerder_geladen_woz AS SELECT * FROM bericht WHERE soort='woz' AND br_orgineel_xml is not null;
```
Verwijder deelberichten zodat alleen de woz berichetn met br_orgineel_xml overblijven
```sql
DELETE FROM bericht WHERE soort = 'woz' and br_orgineel_xml is null;
VACUUM (FULL, FREEZE, VERBOSE, TRUNCATE) bericht;
```

### start de brmo-service
Login en start de procedure "Originele WOZ berichten opnieuw verwerken", dit is een langdurig proces.

_beschikbaar vanaf versie 2.3.3_

terug naar [[Geavanceerde functies]]