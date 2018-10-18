Er zijn verschillende plaatsen waar monitoring van proces informatie beschikbaar is.

### automatisch proces log
In het overzicht van de automatische processen op het betreffende tabblad is aan het eind van iedere regel in de tabel een "log" linkje dat naar de specifieke 
In deze log zijn foutmeldingen en samenvattingen van het specifieke proces.

![Overzicht automatisch proces met log link](Monitoring-1.png)

### applicatie logfile
De applicatie log is te vinden op het betreffende tabblad in de beheer interface, deze toont de laatst paar honderd regels van de logfile, de hele (actuele) logfile kan ook worden gedownloaded.
In deze logfile zijn vooral technische gegevens en foutmeldingen van de brmo-service te vinden.

![Overzicht log file](Monitoring-2.png)


**NB** deze logfile wordt standaard geroteerd nadat deze 10MB groot is geworden, er worden dan maximaal 10 bestanden bijgehouden welke aan een volgnummer hekend kunnen worden. Het is op dit moment niet mogelijk om ook de geroteerde logbestanden vanuit de beheer interface op te halen. Deze logfile kan middels de `log4j.properties` worden geconfigureerd.

### bericht/laadproces opmerkingen

In de lijst met berichten (respectievelijk laadprocessen) kunnen per bericht (laadproces) de details van de verwerking worden bekeken.
In de opmerkingen is te vinden hoe een berciht is verwerkt en eventueel specifieke foutmeldingen die in de verwerking van het bericht zijn opgetreden.

![Overzicht bericht log](Monitoring-4.png)
