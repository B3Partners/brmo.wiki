Het BRKDirectoryScanner proces wordt gebruikt om BRK mutatie berichten (in XML formaat zoals dat uit GDS2 komt) uit een directory op het bestandsysteem in de staging database te laden.


## Configuratie
Bij het aanmaken van een nieuw BRKDirectoryScanner proces in de BRMO dient de scan directory te worden ingevuld. Het proces kan bestanden optioneel naar een archief directory verhuizen. Verder kunnen (optioneel) een label en een [cron expressie](Geplande-taken-configuratie) worden opgegeven.

De BRKDirectoryScanner verwerkt alleen xml bestanden, om een set kadaster zip files die met de hand zijn opgehaald en die allemaal een `MUTBX01.xml` bestand als inhoud hebben uit te pakken kunnen onderstaande batch commando's gebruikt worden:

Windows `cmd` met `7z` programma.
```
for %%F in (*.zip) do ("D:\Program Files\7-Zip\7z" e "%%F" -so >"%%~nF.xml")
```
NB. als het commando met de hand wordt uitgevoerd ipv. als batch file dan moeten de dubbele `%` vervangen worden door enkele.

bash met `unzip` programma
```
for f in *.zip ; do unzip -p "$f" MUTBX01.xml >${f%.zip}.xml; done
```


_[[⇤ terug naar automatische processen overzicht|Automatische-processen]]_