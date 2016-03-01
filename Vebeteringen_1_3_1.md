Samenvatting
+ BAG loader leest alleen nog actuele objecten uit stand
+ laden gaat nu via een aparte job-tabel (snelheid vergroting)
+ bug opgelost  

Details aan verbeteringen in volgende release 1.3.1
* id wordt ambigue opgehaald, ging fout  bij VBO, LIG en STA
* status attribuut BAG objecten verkeerde schrijfwijze in filter
* voeg een ORDER BY toe bij sqlserver pagina queries (als die er niet is)
* Create v_kad_perceel_metgeom.sql
* verblijfsobject, ligplaats, standplaats views waren gekoppeld aan nevenadres
* meerdere gebruiksdoelen in apart record opslaan
* herstart met tellen berichten efficienter gemaakt
* berichten worden nu op juiste volgorde in job tabel gezet
* batch pagineren obv pk van job tabel
* transformatie gaat nu via aparte job tabel
* gebruik oppervlakte_m2 ipv + ' m2' voor oppervlakte
* maak 5 log bestand backups ipv 1
* update scripts voor flevoland
* HACK vanwege Oracle 8000 karakters bug, zie brmo wiki
* batch capacity instelbaar
volgorde in batch op datm, volgordenummer en als laatste object_ref, want dan komen grote berichten niet meteen na elkaar
* BRMO tag library module
* oracle specifieke zaken met betrekking tot aantal cursors uitgezet
* probeer de connectie echt closed te krijgen voor oracle zodat die cursors released worden
* oracle verbinding per bericht afsluiten
* bij retry WAITING worden nu alle jobs meegenomen