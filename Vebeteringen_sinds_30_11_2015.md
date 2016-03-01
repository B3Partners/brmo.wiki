Samenvatting
+ verbeterde logging, ook bij lange processen loopt die niet meer vol
+ MS SQL server toegevoegd
+ onderscheid tussen stand en mutatie lezen
+ herstart van afgebroken proces
+ bugs opgelost

Details van verbetering in 1.3.0 (sinds 30-11-2015)
+ Bij ophalen oud bericht worden nu alle kandidaten opgehaald en gelogd  …	ec60623
+ consequentere logging mbt effect van sql-commando's  …	c55fe19
+ zetten status bericht niet langer in aparte thread,  …	 3178bbd
+ bij checken van berichten niet de inhoud-kolommen ophalen  …	169e6ed
+ BrmoFramework: BRMOException niet onnodig wrappen  …	dceb6cb
+ verplaatsen naar archief via fileutils	bf3c517
+ opmerkingveld wordt nu gevuld bij laden initiele stand  …	2f90980
+ microsoft sql server toegevoegd als ondersteunde db	1a63de0
+ oracle kolomnaam is uppercase  …	7bb623f
+ utility script voor sql server	d0fcad1
+ zolang de schema-export voor sqlserver faalt wordt de juiste versie  …	e267fd9
+ maak de page size voor commit een configuratie optie  …	4babd24
+ als stand wordt ingelezen wordt het volgnummer nu op -1 gezet (om lat…  …	fba9fda
+ Added support to grid for virtualtotal property	ee29cde
+ maak de page size voor commit een configuratie optie op het proces  …	a4e7646
+ Disable autorefresh when store load failes	0a26740
+ beter logging tbv #114	413632f
+ gooi oorspronkelijk exceptie als duplicate key error en dit is niet t…  …	31780ce
+ extra knop bij berichten om alle berichten versneld te transformeren,  …	6b6dc15
+ herstart van WAITING berichten mogelijk gemaakt voor stand-berichten  …	eb2da74
+ tool voor export van mutatie-berichten toegevoegd (todo de daadwerkel…  …	f5a1e65
+ vorig bericht wel opzoeken bij stand indien orderBerichten true is.  …	f052ad9
+ object_ref en datum kunnen null zijn, extra check	0eec6cf
+ bericht timestamp met milliseconds  …	22b11d7
+ berichten met processing status op waiting zetten bij herstart processed  …	e572924
+ bouwen van dist fileset overslaan	a17c103
+ unique index op berichtentabel, zou problemen kunnen voorkomen, uitpr…  …	ae51ac8
+ extra check npe, verbetering logging  …	ff2ae6a
+ datum en object_ref uit header halen bij mutatie	 7c5f422
+ oracle 8000 bytes warning  …	 e6e0b14
+ transformatie van nevenadres van ligplaats werd foutief naar standpla…  …	 f786c89
+ bij het verwerken van berichten wordt de verbinding opnieuw opgebouwd…  …	 1f8ac0d
+ extra knop om WAITING mutatie berichten opnieuw te transformeren	 7e89826
+ lock on connectie, omdat deze periodiek ververst wordt  …	 b85e9c7
+ extra uitleg command line tool	 75cf6da
+ unsupported utility scripts  …	2f8af14
+ status van bericht ook op RSGB_WAITING kunnen zetten  …	 7e6c2b5
+ plaatjes voor wiki	 ff13896
+ bij herstarten nieuw job_id aanmaken  …	 5eba35b
+ commentaar op pv views	 61ce6c3