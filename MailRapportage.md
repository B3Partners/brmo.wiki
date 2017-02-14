Het MailRapportageProces stuurt (periodiek) emails waarin de resultaten van andere automatische processen worden gerapporteerd.

De emails worden afgeleverd bij een komma gescheiden lijst met emailadressen onder Geaddresseerde(n). Meerdere processen kunnen gerapporteerd worden door de proces ID's in te vullen. Tot slot kan nog aangegeven worden welke status gerapporteerd moet worden:
* Alle
* PROCESSING
* WAITING
* ONBEKEND
* ERROR

Hiermee kan de beheerder kiezen of hij alleen foutcondities wil zien of alles.

Voor dit proces kunnen een label (proces ID) en een cron expressie te worden opgegeven. Via een cron [cron expressie](Geplande-taken-configuratie) kan de periodiciteit worden opgegeven.

NB. de applicatie server waarin de BRMO service draait dient geconfigureerd te zijn om mail te kunnen versturen, zie: [[Installatiehandleiding#configureren-javamail-resource]]


_[[⇤ terug naar automatische processen overzicht|Automatische-processen]]_