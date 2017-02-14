Het MaterializedViewRefresh proces kan gebruikt worden om materialized views in het RSGB schema van de BRMO te verversen zodat het verversen niet meer middels externe (batch of database) processen hoeft te lopen.

## Configuratie
Bij het aanmaken van een nieuw MaterializedViewRefresh proces kan een bepaalde materialized view uit de lijst worden gekozen. Verder kunnen (optioneel) een label en een [cron expressie](Geplande-taken-configuratie) worden gegeven.
Indien er geen materialized views in de database beschikbaar zijn is er geen keuze lijst beschikbaar.


_beschikbaar vanaf versie 1.4.2 voor databases die `materialized view` ondersteunen_



_[[⇤ terug naar automatische processen overzicht|Automatische-processen]]_