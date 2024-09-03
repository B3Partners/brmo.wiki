Het **BAG2MutatieProces** proces wordt gebruikt om BAG 2.0 mutatiebestanden te downloaden en eventueel direct te verwerken. Het kan in vier verschillende modussen geconfigureerd worden.

Na het kiezen van een modus wijst het zich vanzelf, hieronder worden de modussen ook beschreven:

## Mutaties verwerken van publieke mirror

In deze modus worden de landelijke dagmutaties gedownload vanaf een publieke mirror zonder authenticatie en wordt de BAG database bijgewerkt. Er is geen [abonnement op mutaties bij het Kadaster](https://www.kadaster.nl/zakelijk/producten/adressen-en-gebouwen/bag-2.0-extract) (&euro; 180 per maand voor landelijke dagmutaties, gratis voor overheidsorganisaties) vereist. Standaard wordt de URL ingevuld van de [mirror](https://bag.b3p.nl/dagmutaties/bestanden.json) met de landelijke dagmutaties van B3Partners.

## Mutaties verwerken van BAG Bestanden service van het Kadaster

In deze modus worden de mutaties gedownload en verwerkt vanaf de [BAG Bestanden](https://bag.kadaster.nl/lvbag/bag-bestanden/) service van het Kadaster. Het is nodig om de gebruikersnaam en wachtwoord van het account dat toegang heeft tot [BAG Bestanden](https://bag.kadaster.nl/lvbag/bag-bestanden/) via [Mijn Kadaster](https://mijn.kadaster.nl) in te vullen. Een PKIoverheid certificaat is niet nodig, aangezien niet de [GDS2 SOAP service](https://www.kadaster.nl/-/handleiding-soap-service-bag-2.0-extract) wordt gebruikt maar de onderliggende [REST API](https://bag.kadaster.nl/lvbag/bag-bestanden/api/bestanden) van de BAG Bestanden webapplicatie.

Standaard worden de landelijke dagmutaties gedownload en verwerkt. Het is mogelijk om landelijke maandmutaties of gemeentelijke maandmutaties te selecteren door de "Query parameter voor bestandenlijst" in te vullen. Zie de [documentatie van de command-line tool](https://github.com/B3Partners/brmo/tree/master/bag2-loader#met-een-mijn-kadaster-account) voor meer informatie.

## Mutaties downloaden van BAG Bestanden service naar directory

Gebruik deze modus om de mutatiebestanden op te slaan in een directory zonder de BAG database bij te werken. Deze modus kan gebruikt worden om de mutatiebestanden te delen, bijvoorbeeld via een share met een andere brmo-service instantie die de bestanden verwerkt in de modus "mutaties verwerken vanuit directory" of om zelf een publieke mirror op te zetten. 

Een publieke mirror opzetten kan ook makkelijk met de command-line tool. Zie [deze Docker Compose stack](https://github.com/B3Partners/brmo/blob/master/bag2-loader/bestanden-mirror-docker-compose.yml) voor meer informatie.

## Mutaties verwerken vanuit directory

Als de instantie van brmo-service geen internettoegang heeft maar wel toegang tot mutatiebestanden via bijvoorbeeld een share, kan deze modus worden gebruikt om mutatiebestanden uit een directory te verwerken.

## Meer documentatie

Zie de pagina [[BAG 2.0 inladen|BAG2-laden]] voor documentatie over het inladen van de stand en ook de [documentatie van de command-line tool](https://github.com/B3Partners/brmo/tree/master/bag2-loader).

_beschikbaar vanaf versie 2.2.0_

_[[⇤ terug naar automatische processen overzicht|Automatische-processen]]_

