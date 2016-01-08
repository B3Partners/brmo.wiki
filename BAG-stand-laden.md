Een BAG stand bestaat uit een set van 7 zip/xml bestanden. Op dit moment worden de typen niet gesorteerd tijdens transformatie en dat kan een probleem opleveren vanwege de referentie die verschillende objecten hebben naar andere.

## Laadvolgorde
De volgorde van laden is niet zo heel belangrijk; immers voor ieder bestand wordt een nieuw laadproces aangemaakt. 

1. E:\Deploy\brmotest\BAG Amstelveen\unzipped\1050LIG08032011-01022011.ZIP
1. E:\Deploy\brmotest\BAG Amstelveen\unzipped\1050NUM08032011-01022011.ZIP
1. E:\Deploy\brmotest\BAG Amstelveen\unzipped\1050OPR08032011-01022011.ZIP
1. E:\Deploy\brmotest\BAG Amstelveen\unzipped\1050PND08032011-01022011.ZIP
1. E:\Deploy\brmotest\BAG Amstelveen\unzipped\1050STA08032011-01022011.ZIP
1. E:\Deploy\brmotest\BAG Amstelveen\unzipped\1050VBO08032011-01022011.ZIP
1. E:\Deploy\brmotest\BAG Amstelveen\unzipped\1050WPL08032011-01022011.ZIP

Het laden van bovenstaande bestandenlijst levert bijvoorbeeld de volgende laadprocessen op:

![laadprocessen](Laadproces/laadprocessen.png)


## Transformatie volgorde
De volgorde van transformeren is wel belangrijk; hou de onderstaande volgorde aan:

1. WPL - Woonplaats
1. PND - Pand
1. OPR - Openbare ruimte
1. NUM - Nummeraanduiding
1. LIG - Ligplaats 
1. STA - Standplaats
1. VBO - Verblijfsobject

Dit kan door per (selectie/set van) laadprocessen te transformeren.