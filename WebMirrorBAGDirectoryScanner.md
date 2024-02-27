**Verwijderd in versie 4.0.0** gebruik [[BAG2MutatieProces]]

***

De WebMirrorBAGDirectoryScanner is een automatisch proces dat BAG mutaties van een [mirror site](http://files.b3p.nl/brmo/bag/) kan ophalen en laden.

## Configuratie
Bij het aanmaken van een nieuw proces dienen in ieder geval de "scan directory url" en de "css path expressie" te worden ingevuld. Onderstaande tabel heeft een aantal voorbeelden. 
Dit kan nu ook nog via http, maar https heeft de voorkeur

| scan directory URL | css path expressie |
|---|---|
|`http(s)://files.b3p.nl/brmo/bag/` |`td:nth-child(2) > a[href]` |
|`http(s)://mirror.openstreetmap.nl/bag/mutatie/?order=d` |`td:nth-child(2) > a[href]` |

Verder kunnen (optioneel) een label en een [cron expressie](Geplande-taken-configuratie) worden gegeven.

### Opslaan downloads
Optioneel kan een archief directory worden aangegeven om de `.zip` bestanden die gedownload zijn lokaal op te slaan. Als het veld leeg is worden de bestanden niet opgeslagen (wel worden de mutatie berichten in de staging database gezet).

![configuratie overzicht web mirror BAG directory scanner](WebMirrorBAGDirectoryScanner-1.png)


_verwijderd in versie 4.0.0_

_[[⇤ terug naar automatische processen overzicht|Automatische-processen]]_
