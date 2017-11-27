Het TOpNLScannerProces is gemaakt om de BRT bestanden van het bestandssysteem in de database te kunnen laden.

Om de bestanden in te laden, kunt u de .gml bestanden op het bestandssysteem plaatsen. Op dit moment staan de namen van de submappen vast:
* Topnl  
  * Top10NL  
  * Top50NL  
  * Top100NL  
  * Top250NL  


Bij het aanmaken van een nieuw TopNLScannerProces proces in de BRMO dient de scan directory te worden ingevuld. Verder kunnen (optioneel) een label en een cron expressie worden gegeven.
![](TopNLScannerProces.png)

## download scripts
Hieronder zijn en tweetal voorbeelden gegeven voor het downloaden van een set kaartbladen.

```bash
#!/bin/bash
#
# script om topnl bladen op te halen bij pdok
#
mkdir -p ./Top{10,50,100,250}NL

echo "start ophalen: $(date)" >> topnl-download.log

echo "start ophalen top10nl" >> topnl-download.log
wget --no-verbose --append-output=topnl-download.log --tries=5 --timeout=60 --waitretry=300 --user-agent="" "http://geodata.nationaalgeoregister.nl/top10nlv2/extract/kaartbladen/TOP10NL_07W.zip?formaat=gml" --output-document=./Top10NL/TOP10NL_07W.zip
wget --no-verbose --append-output=topnl-download.log --tries=5 --timeout=60 --waitretry=300 --user-agent="" "http://geodata.nationaalgeoregister.nl/top10nlv2/extract/kaartbladen/TOP10NL_12W.zip?formaat=gml" --output-document=./Top10NL/TOP10NL_12W.zip
wget --no-verbose --append-output=topnl-download.log --tries=5 --timeout=60 --waitretry=300 --user-agent="" "http://geodata.nationaalgeoregister.nl/top10nlv2/extract/kaartbladen/TOP10NL_12O.zip?formaat=gml" --output-document=./Top10NL/TOP10NL_12O.zip

echo "start ophalen top50nl" >> topnl-download.log
wget --no-verbose --append-output=topnl-download.log --tries=5 --timeout=60 --waitretry=300 --user-agent="" "http://geodata.nationaalgeoregister.nl/top50nl/extract/kaartbladen/TOP50NL_07W.zip?formaat=gml" --output-document=./Top50NL/TOP50NL_07W.zip
wget --no-verbose --append-output=topnl-download.log --tries=5 --timeout=60 --waitretry=300 --user-agent="" "http://geodata.nationaalgeoregister.nl/top50nl/extract/kaartbladen/TOP50NL_12W.zip?formaat=gml" --output-document=./Top50NL/TOP50NL_12W.zip
wget --no-verbose --append-output=topnl-download.log --tries=5 --timeout=60 --waitretry=300 --user-agent="" "http://geodata.nationaalgeoregister.nl/top50nl/extract/kaartbladen/TOP50NL_12O.zip?formaat=gml" --output-document=./Top50NL/TOP50NL_12O.zip

echo "start ophalen top100nl" >> topnl-download.log
wget --no-verbose --append-output=topnl-download.log --tries=5 --timeout=60 --waitretry=300 --user-agent="" "http://geodata.nationaalgeoregister.nl/top100nl/extract/chunkdata/top100nl_gml_filechunks.zip?formaat=gml" --output-document=./Top100NL/TOP100NL.zip

echo "start ophalen top250nl" >> topnl-download.log
wget --no-verbose --append-output=topnl-download.log --tries=5 --timeout=60 --waitretry=300 --user-agent="" "http://geodata.nationaalgeoregister.nl/top250nl/extract/kaartbladtotaal/top250nl.zip?formaat=gml" --output-document=./Top250NL/TOP250NL.zip

echo "einde ophalen: $(date)" >> topnl-download.log

echo "maak backup van de GML van de vorige run als backup-$(date -Idate).tar.gz" >> topnl-download.log
tar --exclude=*.zip -cvzf backup-$(date -Idate).tar.gz ./Top{10,50,100,250}NL

echo "uitpakken zipfile downloads" >> topnl-download.log
rm -rf *.gml
find . -name "*.zip" | while read filename; do unzip -j -o -d "`dirname "$filename"`" "$filename" *.gml >> topnl-download.log; done;

echo "klaar met uitpakken" >> topnl-download.log

```

```ps1

# dat komt nog

```