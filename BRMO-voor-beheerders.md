## introductie 

BasisRegistraties MidOffice is een centrale database, een voorziening voor het opslaan van basisregistraties. Het is een implementatie van het RSGB (Referentiemodel Stelsel van Gemeentelijke Basisgegevens) datamodel, ontwikkeld door het Kwaliteitsinstituut Nederlandse Gemeenten (KING).  

[Introductie brmo](https://github.com/B3Partners/brmo/wiki)

## werking

In de werking van de BRMO-service kunnen we twee hoofd fasen onderscheiden: 
1. Het ophalen van gegevens bij/van een basisregistratie en ‘staging’ (klaarzetten) 
2. Het transformeren van data basisregistratie naar RSGB (definitief beschikbaar maken)

### introductie

De verschillende taken binnen de BRMO-service worden uitgevoerd middels Automatische Processen. Automatische processen kunnen via een taakplanner worden gestart en/of met de hand.

Automatische processen worden aangemaakt en beheerd vanuit de beheer interface, er is een apart tabblad met automatische processen. Om een nieuw proces aan te maken maak je een keuze uit de lijst en gebruik je vervolgens de "Nieuw" knop. Hierna kan/moet het proces verder worden geconfigureerd.

### automatische processen

BRMO-service heeft Automatische Processen welke in 4 categoriën onder te verdelen zijn. 

[Overzicht automatische processen](https://github.com/B3Partners/brmo/wiki/Automatische-processen#beschikbare-processen)


### geavanceerde functies

Geavanceerde functies hebben betrekking op beheer van de staging database. (exporteren, repareren, archivereb/verwijderen)

[Overzicht geavanceerde functies](https://github.com/B3Partners/brmo/wiki/Geavanceerde-functies)

### snelle updates

Te gebruiken bij fouten in datamodel of transformatie. Doel is om deel vd berichten nog eens te transformeren, veelal zal in de upgrade instructies vermeld worden als dit gedaan dient te worden..

[Overzicht snelle updates](https://github.com/B3Partners/brmo/wiki/Snelle-updates)

## monitoring

Bij problemen wilt u kunnen zoeken naar oorzaken, onder de motorkap van het voertuig kijken. Wanneer iets mis is gegaan: waar en hoe? 
[Overzicht Monitoring](https://github.com/B3Partners/brmo/wiki/Monitoring)

1. logging per automatisch proces
1. logging per bericht
1. applicatie logfile

## dagelijks beheer en troubleshooting

- status checks
- opmerkingen inspectie
- logfiles
- berichten opzoeken in de database
