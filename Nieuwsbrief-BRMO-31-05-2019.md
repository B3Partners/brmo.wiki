Vanwege de staking in het openbare vervoer en de onmogelijkheid om op korte termijn een nieuwe datum te vinden voor ons periodiek gebruikersoverleg sturen wij u nu een nieuwsbrief met de laatste stand van zaken. Het volgende overleg van  3 september 2019 zal weer zoals gebruikelijk bij BIJ12 plaatsvinden.

**BRMO gegevensmagazijn**

Met betrekking tot de BRMO zijn wij vooral heel druk geweest met het oplossen van speciale situaties. Hierdoor is de geplande nieuwe release (v1.6.4) met de bijgewerkte views nog niet gedaan. Er wordt nu nog druk gewerkt aan de lader voor GBA-informatie.

Er is gebleken dat voor Oracle het verversen van de materialized views te traag gaat bij grote hoeveelheden records. Processen die voor PostgreSQL minuten tot hooguit een uur duren, kunnen bij Oracle meerdere dagen in beslag nemen. Er is veel onderzoek gedaan en verschillende optimalisaties zijn gevonden. Het lijkt nu mogelijk het gehele proces in enige uren te doen; hiermee wordt een vernieuwing elke nacht weer haalbaar. Om dit geautomatiseerd te doen, moet de BRMO aangepast worden.

De directory scanner is er voor bedoeld om het aanleverproces te ontkoppelen van het werkingsproces. Er is gebleken dat als de berichten van verschillende bronnen komen en zelfde berichten in verschillende bestanden zitten, dan de directory scanner hier niet mee om kan gaan. Hiervoor is een speciale release gemaakt.

Tijdens het vorige overleg hebben we op initiatief van Zeeland gesproken over het toevoegen van een controlemodule om zeker te kunnen stellen (ook achteraf) dat alle BRK berichten ook daadwerkelijk ontvangen en verwerkt zijn. Na het overleg hebben verschillende organisaties verder overlegd en is overeenstemming ontstaan over de financiering. We verwachten in week 28 de werkzaamheden te kunnen afronden. Dank aan alle organisaties die meefinancieren: Noord-Brabant, Overijssel, Gelderland, Zeeland, De Dommel.

Zeeland heeft ook nu een voorstel voor gezamenlijk financiering:  het toevoegen van een generator van postcode6-kaart aan de BRMO. De kwaliteit is als beschreven in de blog van ruimtebewust (http://ruimtebewust.nl/qgis/postcodekaart_nederland_vanuit_de_bag/) met als extra toevoeging dat de postcode gebieden zijn afgesneden op de woonplaatsgrens (elke postcode maar in één woonplaats) en slivers zijn grotendeels opgeruimd. De kosten zijn 3360 euro excl. BTW. Graag horen we wie mee wil doen aan de financiering!

Tot slot, van P8 is verder geen nieuws; zodra de nieuwe versie van de BRMO gereed zullen, zullen de bijbehorende views worden getest tegen het koppelvlak van P8. De volgende versie zal voor het volgende overleg worden uitgebracht.

**Tailormap/Flamingo GISviewer**

In de afgelopen periode hebben we Tailormap/Flamingo 5.4.0 (stabiele versie) uitgebracht. Op de beide ondersteunde releases 5.2 en 5.4 is ook nog een maintenance release uitgebracht. De nieuwste stabiele release is hiermee 5.4.1 en hierin zitten de volgende zaken:

* Printstylesheets voor papierformaten A5, A4, A3 en A0.
* Een extra component: extended edit. Dit component is ontwikkeld met de bedoeling makkelijk, in het veld controles van objecten uit te voeren.
* Een uitbreiding van de functionaliteit van het teken-component
* Een uitbreiding van de Boomstructuur met Kaarten van de viewer-admin. Bij het bewerken van een kaartgroep, kan een eerder geconfigureerde kaartlaag aangeklikt worden. De uitbreiding zorgt er nu voor dat de service waar deze kaartlaag uit komt, automatisch zichtbaar gemaakt wordt. Dit scheelt een hoop zoekwerk voor de beheerder in het gegevensregister.
* Naast Oracle en Postgis, is het nu weer mogelijk om Microsoft SQL Server te gebruiken als configuratiedatabase en als attribuutbron. Het voordeel voor de huidige gebruikers is dat er nu makkelijker aangesloten kan worden op externe SQL Server databases.
* Oplossingen voor verschillende kleine bugs

Tailormap/Flamingo is een webapplicatie die eerst een kleine pagina laadt en vervolgens de gehele configuratie ophaald. Hierdoor start de GISviewer snel en kan meteen een laadanimatie tonen. Er is gebleken dat bij erg trage internetverbinding het laden van de configuratie langer duurt dan de timeout; het laadproces wordt dan afgebroken en er wordt geen GISviewer getoond. In de afgelopen periode hebben we het configuratiebestand sterk verkleind. De GISviewer zal nu ook bij trage internetverbindingen meestal starten.

Naast de stabiele versie zijn er ook verschillende releases van de innovatieve versie uitgebracht. We zitten nu op versie v5.5.2. De belangrijkste verbeteringen zijn:

* objecten in de kaart kunnen oplichten na selectie (beter onderscheid van andere objecten)
* een gebruiker kan bij kaartlaag met meerdere SLD's zelf kiezen welke verbeelding getoond moet worden (kaart hoeft maar één keer geconfigureerd te worden)
* nieuwe Streetsmart API wordt ondersteund


Tot zover de ontwikkelingen bij BRMO en Tailormap/Flamingo. Wij horen graag uw opmerkingen en commentaar via de nieuwsgroep of via directe email. 