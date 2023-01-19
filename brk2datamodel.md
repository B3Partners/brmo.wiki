classDiagram
direction BT
class node23 {
   numeric(4) huisnummer  /* Een door of namens het gemeentebestuur ten aanzien van een ad... */
   varchar(1) huisletter  /* Een door of namens het gemeentebestuur ten aanzien van een ad... */
   varchar(4) huisnummertoevoeging  /* Een door of namens het gemeentebestuur ten aanzien van een ad... */
   numeric(6) postbusnummer  /* Het postbusnummer van een postbuslocatie is het nummer van ee... */
   varchar(6) postcode  /* De postcode van het gebouw waarin de postbus zich bevindt of ... */
   varchar(80) openbareruimtenaam  /* De naam die aan een openbare ruimte is toegekend in een daart... */
   varchar(80) woonplaatsnaam  /* De woonplaats waarin de postbus zich bevindt of de benaming v... */
   varchar(16) nummeraanduiding  /* Het nummer van de door het bevoegde gemeentelijke orgaan als ... */
   varchar(16) adresseerbaarobject  /* Een adresseerbaar object is een object waaraan adressen ingev... */
   varchar(16) verblijfsobject  /* Het nummer van de door het bevoegde gemeentelijke orgaan als ... */
   varchar(16) standplaats  /* Het nummer van de door het bevoegde gemeentelijke orgaan als ... */
   varchar(16) ligplaats  /* Het nummer van de door het bevoegde gemeentelijke orgaan als ... */
   varchar(16) hoofdadres  /* Referentie naar de betreffende objectlocatie. */
   varchar(16) nevenadres  /* Referentie naar de betreffende objectlocatie. */
   varchar(200) buitenlandadres  /* Het adres is een combinatie van de straat en huisnummer. */
   varchar(200) buitenlandwoonplaats  /* Woonplaats is de combinatie van een eventuele postcode en woo... */
   varchar(150) buitenlandregio  /* Regio is de naam van een of meer geografische gebieden als gr... */
   varchar(40) land  /* Land is een topografische - en internationaal rechtserkende e... */
   varchar(255) identificatie  /* Identificatie is een door het Kadaster toegekend landelijk un... */
}
class node25 {
   varchar(255) hoofdsplitsing  /* Een Hoofdsplitsing is het gesplitste Zakelijk recht van 1 of ... */
   varchar(255) identificatie  /* Identificatie is een door het Kadaster toegekend landelijk un... */
}
class appartementsrecht_archief {
   varchar(255) hoofdsplitsing
   varchar(255) identificatie
   date begingeldigheid
}
class node2 {
   varchar(255) waarde
   varchar(255) naam
}
class node6 {
   boolean indicatieoverleden  /* Natuurlijk persoon is al dan niet overleden en is niet gekopp... */
   boolean indicatieafschermingpersoonsgegevens  /* Indicatie Afscherming Persoonsgegevens is een indicatie om aa... */
   varchar bsn  /* Het BSN is het burgerservicenummer van de persoon. */
   varchar(10) adellijketitelofpredicaat  /* De adellijke titel of het predikaat dat behoort tot de naam v... */
   varchar(72) aanduidingnaamgebruik  /* Een aanduiding voor de wijze van aanschrijving van de ingesch... */
   varchar(40) landwaarnaarvertrokken  /* Het land dat de ingeschrevene opgeeft bij vertrek naar het bu... */
   geslachtsnaam  /* De geslachtsnaam is de (geslachts)naam waarvan de eventueel a... */ varchar(200)
   varchar(200) voornamen  /* De voornamen zijn de verzameling namen die, gescheiden door s... */
   varchar(10) voorvoegselsgeslachtsnaam  /* Voorvoegselsgeslachtsnaam zijn dat deel van de geslachtsnaam ... */
   varchar(8) geslacht  /* De geslachtsaanduiding is een gegeven over het geslacht van d... */
   varchar(10) geboortedatum  /* De geboortedatum is de datum waarop de persoon is geboren. */
   varchar(80) geboorteplaats  /* De geboorteplaats is de plaats of een plaatsbepaling, die aan... */
   varchar(40) geboorteland  /* Het geboorteland is de naam, die het land aangeeft waar de pe... */
   boolean indicatiegeheim  /* Een aanduiding die aangeeft dat gegevens van een persoon wel ... */
   varchar(10) datumoverlijden  /* Datum overlijden is de datum waarop de persoon overleden is. */
   partnergeslachtsnaam  /* De geslachtsnaam van de partner is de (geslachts)naam waarvan... */ varchar(200)
   varchar(200) partnervoornamen  /* De voornamen van de partner zijn de verzameling namen die, ge... */
   varchar(10) partnervoorvoegselsgeslachtsnaam  /* Dat deel van de geslachtsnaam van de partner dat voorkomt in ... */
   varchar(255) identificatie  /* Identificatie is een door het Kadaster toegekend landelijk un... */
}
class node16 {
   varchar(200) statutairenaam  /* Statutaire naam is de naam van de Niet-Natuurlijk Persoon zoa... */
   varchar(52) rechtsvorm  /* Rechtsvorm is de rechtsvorm van de Rechtspersoon. */
   varchar(40) statutairezetel  /* Statutaire zetel is de plaats waar een Rechtspersoon volgens ... */
   varchar(9) rsin  /* Het RSIN is het Rechtspersonen Samenwerkingsverbanden Informa... */
   varchar(8) kvknummer  /* Het KvKNummer is een uniek identificerend administratienummer... */
   varchar(255) identificatie  /* Identificatie is een door het Kadaster toegekend landelijk un... */
}
class node22 {
   varchar(29) koppelingswijze  /* Koppelingswijze is de beschrijving van de manier waarop de ko... */
   varchar heeft  /* Referentie naar de betreffende onroerende zaak. */
   varchar betreft  /* Referentie naar het betreffende adres. */
}
class objectlocatie_archief {
   varchar(29) koppelingswijze
   varchar(255) heeft
   varchar(255) betreft
   date begingeldigheid
}
class node27 {
   date begingeldigheid  /* BRMO: metadata tbv archivering, datum van bericht. */
   date eindegeldigheid  /* BRMO: metadata tbv archivering, datum van opvolgend bericht. */
   numeric(4) akrkadastralegemeentecode  /* De kadastrale gemeente, deel van de kadastrale aanduiding van... */
   varchar(5) akrkadastralegemeente  /* De kadastrale gemeente, deel van de kadastrale aanduiding van... */
   numeric(4) kadastralegemeentecode  /* De kadastrale gemeente, deel van de kadastrale aanduiding van... */
   varchar(30) kadastralegemeente  /* De kadastrale gemeente, deel van de kadastrale aanduiding van... */
   varchar(2) sectie  /* Sectie is een onderverdeling van de kadastrale gemeente, bedo... */
   numeric(5) perceelnummer  /* Het perceelnummer dat een geheel perceel of een complex uniek... */
   numeric(4) appartementsrechtvolgnummer  /* Nummer dat het kadastraal object uniek identificeert als een ... */
   numeric(9) landinrichtingsrente_bedrag  /* Het bedrag waarmee de Onroerende zaak is belast in het kader ... */
   integer landinrichtingsrente_jaar  /* Het laatste kalenderjaar waarin de rente in het kader van lan... */
   varchar(65) aard_cultuur_onbebouwd  /* AardCultuurOnbebouwd is een aanduiding voor aard van het gebr... */
   varchar(65) aard_cultuur_bebouwd  /* AardCultuurBebouwd is een aanduiding voor aard van het gebrui... */
   numeric(9) koopsom_bedrag  /* Het in een ter inschrijving aangeboden stuk vermelde bedrag, ... */
   integer koopsom_koopjaar  /* Het jaar waarin het belangrijkste recht van het kadastraal ob... */
   boolean koopsom_indicatiemeerobjecten  /* Geeft aan of de koopsom betrekking heeft op meer dan 1 kadast... */
   varchar(4000) toelichtingbewaarder  /* Toelichting bewaarder is een toelichtende tekst van de bewaar... */
   tijdstipontstaanobject  /* Tijdstip onstaan object is datum en (als beschikbaar) het tij... */ timestamp
   timestamp oudstdigitaalbekend  /* OudstDigitaalBekend is de datum waarop het object voor het ee... */
   varchar(255) identificatie  /* Identificatie is een door het Kadaster toegekend landelijk un... */
}
class onroerendezaak_archief {
   date eindegeldigheid
   numeric(4) akrkadastralegemeentecode
   varchar(5) akrkadastralegemeente
   numeric(4) kadastralegemeentecode
   varchar(30) kadastralegemeente
   varchar(2) sectie
   numeric(5) perceelnummer
   numeric(4) appartementsrechtvolgnummer
   numeric(9) landinrichtingsrente_bedrag
   integer landinrichtingsrente_jaar
   varchar(65) aard_cultuur_onbebouwd
   varchar(65) aard_cultuur_bebouwd
   numeric(9) koopsom_bedrag
   integer koopsom_koopjaar
   boolean koopsom_indicatiemeerobjecten
   varchar(4000) toelichtingbewaarder
   timestamp tijdstipontstaanobject
   timestamp oudstdigitaalbekend
   varchar ontstaanuit
   varchar(255) identificatie
   date begingeldigheid
}
class node15 {
   boolean inonderzoek  /* Één of meer objecten uit het werkingsgebied van de publiekrec... */
   varchar beperkt  /* De onroerende zaak waarop de beperking is gevestigd. */
   varchar leidttot  /* De publiekrechtelijkebeperking. */
}
class onroerendezaakbeperking_archief {
   boolean inonderzoek
   varchar(255) beperkt
   varchar(255) leidttot
   date begingeldigheid
}
class node9 {
   date begingeldigheid  /* BRMO: metadata tbv archivering, datum van bericht. */
   varchar(65) aard  /* Aard is een aanduiding voor de aard van de filiatie. */
   varchar onroerendezaak  /* De ontstane onroerende zaak */
   betreft  /* De betreffende (bron) onroerende zaak. */ varchar(255)
}
class onroerendezaakfiliatie_archief {
   varchar(65) aard
   varchar(255) onroerendezaak
   varchar(255) betreft
   date begingeldigheid
}
class node28 {
   geometry(multipolygon,28992) begrenzing_perceel  /* Begrenzing perceel is het geheel van lijnketens waarmee de vl... */
   numeric(9,1) kadastralegrootte  /* Oppervlak grootte, in vierkante meters. */
   varchar(100) soortgrootte  /* Geeft aan of de grootte van het perceel voorlopig, administra... */
   numeric(3,1) perceelnummerrotatie  /* Rotatie van het perceelnummer, in een hoek tussen de -90 +90 ... */
   numeric(20,10) perceelnummer_deltax  /* Verschuiving op de X as. */
   numeric(20,10) perceelnummer_deltay  /* Verschuiving op de Y as. */
   geometry(point,28992) plaatscoordinaten  /* Betreft de plaatsing van het perceelnummer bij verbeelding op... */
   boolean meettariefverschuldigd  /* Meettarief verschuldigd is een indicatie voor het verschuldig... */
   varchar(255) identificatie  /* Identificatie is een door het Kadaster toegekend landelijk un... */
}
class perceel_archief {
   geometry(multipolygon,28992) begrenzing_perceel
   numeric(9,1) kadastralegrootte
   varchar(100) soortgrootte
   numeric(3,1) perceelnummerrotatie
   numeric(20,10) perceelnummer_deltax
   numeric(20,10) perceelnummer_deltay
   geometry(point,28992) plaatscoordinaten
   boolean meettariefverschuldigd
   varchar(255) identificatie
   date begingeldigheid
}
class node4 {
   varchar(33) beschikkingsbevoegdheid  /* Beschikkingsbevoegdheid is een aanduiding van de beschikkings... */
   boolean indicatieniettoonbarediakriet  /* Indicatie niet toonbare diakriet geeft aan of de naam van een... */
   varchar postlocatie  /* Postadres, referentie naar adres */
   varchar woonlocatie  /* Woonadres, referentie naar adres */
   varchar(21) soort  /* tbv. datamodel: om opzoeken van de bijhorende persoonsgegeven... */
   varchar(255) identificatie  /* Identificatie is een door het Kadaster toegekend landelijk un... */
}
class node13 {
   varchar(255) grondslag  /* De grondslag is een verwijzing naar de wet waar de publiekrec... */
   date datuminwerking  /* datumInWerking wordt overgenomen in het LTO van de PB */
   date datumbeeindiging  /* datumBeeindiging wordt overgenomen in het LTV van de PB */
   varchar isgebaseerdop  /* Het stukdeel onderliggende de beperking. */
   varchar bevoegdgezag  /* De niet-natuurlijk persoon die beheerder is. */
   varchar(255) identificatie  /* Identificatie is een door het Kadaster toegekend landelijk un... */
}
class publiekrechtelijkebeperking_archief {
   varchar(255) grondslag
   date datuminwerking
   date datumbeeindiging
   varchar isgebaseerdop
   varchar(255) bevoegdgezag
   varchar(255) identificatie
   date begingeldigheid
}
class node19 {
   varchar(255) aard  /* Een aanduiding voor de aard van het recht of de soort van de ... */
   varchar(4000) toelichtingbewaarder  /* Toelichting bewaarder is een toelichtende tekst van de bewaar... */
   varchar(255) isgebaseerdop  /* Relatie naar het aan het recht onderliggende stukdeel. */
   varchar(255) isgebaseerdop2  /* Relatie naar het aan het recht onderliggende stukdeel. */
   varchar(255) betreft  /* Betreft zakelijk recht. */
   varchar rustop  /* Relatie van zakelijk recht naar onroerende zaak. */
   isontstaanuit  /* Relatie van zakelijk recht naar (appartementsrecht) splitsing. */ varchar
   isbetrokkenbij  /* Relatie van zakelijk recht naar (appartementsrecht) splitsing. */ varchar
   varchar isbestemdtot  /* Relatie van zakelijk recht naar mandeligheid. */
   varchar(22) soort  /* Soort is een nadere aanduiding van de erfpachtcanon. */
   numeric(9) jaarlijksbedrag  /* Jaarlijksbedrag is het bedrag dat jaarlijks als erpachtcanon ... */
   boolean jaarlijksbedragbetreftmeerdere_oz  /* Betreft meer onroerende zaken is een indicatie waarmee wordt ... */
   date einddatumafkoop  /* Erfpachtcanon afkoop, dit is niet hetzelfde als de historieve... */
   boolean indicatieoudeonroerendezaakbetrokken  /* Met deze indicatie wordt aangegeven dat de erfpacht oorspronk... */
   heefthoofdzaak  /* Een Hoofdzaak is een onroerende zaak die een (aandeel in) een... */ varchar
   varchar heeftverenigingvaneigenaren
   numeric(32) aandeel_teller  /* Het aantal delen. Aandeel in Recht is het aandeel waarvoor ee... */
   numeric(32) aandeel_noemer  /* De noemer van het deel. Aandeel in Recht is het aandeel waarv... */
   varchar(43) burgerlijkestaattentijdevanverkrijging  /* Burgerlijke staat tijdens verkrijging is een aanduiding voor ... */
   varchar(26) verkregennamenssamenwerkingsverband  /* Verkregen namens samenwerkingsverband is de aard van het same... */
   varchar van  /* Relatie van tenaamstelling naar zakelijk recht */
   varchar betrokkenpartner  /* Relatie van tenaamstelling naar natuurlijk persoon */
   varchar geldtvoor  /* Relatie van tenaamstelling naar gezamenlijk aandeel */
   varchar betrokkensamenwerkingsverband  /* Relatie van tenaamstelling naar niet-natuurlijk persoon */
   varchar betrokkengorzenenaanwassen  /* Relatie van tenaamstelling naar niet-natuurlijk persoon */
   varchar tennamevan  /* Relatie van tenaamstelling naar persoon */
   varchar(4000) omschrijving  /* Omschrijving is de nadere beschrijving van de aantekening. */
   date einddatumrecht  /* De datum waarop een recht eindigt. Einddatum van een tenaamst... */
   date einddatum  /* Einddatum is de datum waarop de geldigheid van de aantekening... */
   boolean betreftgedeeltevanperceel  /* BetreftGedeelteVanPerceel is een aanduiding of de aantekening... */
   varchar aantekeningkadastraalobject  /* Relatie van aantekening naar onroerende zaak. */
   varchar betrokkenpersoon  /* Relatie van aantekening naar persoon */
   date begingeldigheid  /* BRMO: metadata tbv archivering, datum van bericht. */
   varchar(255) identificatie  /* Identificatie is een door het Kadaster toegekend landelijk un... */
}
class node11 {
   varchar aantekening  /* De aantekening */
   varchar tenaamstelling  /* De aangetekende tenaamstelling */
}
class recht_aantekeningrecht_archief {
   varchar(255) aantekening
   varchar(255) tenaamstelling
   date begingeldigheid
}
class recht_archief {
   varchar(255) aard
   varchar(4000) toelichtingbewaarder
   varchar(255) isgebaseerdop
   varchar(255) isgebaseerdop2
   varchar(255) betreft
   varchar(255) rustop
   varchar(255) isontstaanuit
   varchar(255) isbetrokkenbij
   varchar(255) isbestemdtot
   varchar(22) soort
   numeric(9) jaarlijksbedrag
   boolean jaarlijksbedragbetreftmeerdere_oz
   date einddatumafkoop
   boolean indicatieoudeonroerendezaakbetrokken
   varchar(255) heefthoofdzaak
   varchar(255) heeftverenigingvaneigenaren
   numeric(32) aandeel_teller
   numeric(32) aandeel_noemer
   varchar(43) burgerlijkestaattentijdevanverkrijging
   varchar(26) verkregennamenssamenwerkingsverband
   varchar(255) van
   varchar(255) betrokkenpartner
   varchar(255) geldtvoor
   varchar(255) betrokkensamenwerkingsverband
   varchar(255) betrokkengorzenenaanwassen
   varchar(255) tennamevan
   varchar(4000) omschrijving
   date einddatumrecht
   date einddatum
   boolean betreftgedeeltevanperceel
   varchar(255) aantekeningkadastraalobject
   varchar(255) betrokkenpersoon
   date eindegeldigheid
   varchar(255) identificatie
   date begingeldigheid
}
class node10 {
   varchar zakelijkrecht  /* Het zakelijk recht. */
   varchar isbelastmet  /* Het belastende zakelijk recht */
}
class recht_isbelastmet_archief {
   varchar(255) zakelijkrecht
   varchar(255) isbelastmet
   date begingeldigheid
}
class node7 {
   varchar zakelijkrecht  /* Het zakelijk recht */
   varchar(255) tenaamstelling  /* De beperkte tenaamstelling */
}
class recht_isbeperkttot_archief {
   varchar(255) zakelijkrecht
   varchar(255) tenaamstelling
   date begingeldigheid
}
class node3 {
   varchar(4000) toelichtingbewaarder  /* Toelichting bewaarder is een toelichtende tekst van de bewaar... */
   varchar(16) portefeuillenummer  /* Ambtelijk correctie gegeven identificatie */
   varchar(5) deel  /* De aanduiding van het deel binnen de reeks in het register, w... */
   varchar(5) nummer  /* Het het volgnummer van het stuk binnen het deel van het regis... */
   reeks  /* Verwijzing naar de oorspronkelijke (mogelijk tussentijds verv... */ varchar(19)
   varchar(5) registercode  /* De registercode is de aanduiding van het het register waarin ... */
   varchar(16) soortregister  /* Een aanduiding van de hoofdcategorie van een ter inschrijving... */
   timestamp tijdstipaanbieding  /* TijdstipAanbieding is het tijdstip waarop een ter inschrijvin... */
   timestamp tijdstipondertekening  /* Tijdstip ondertekening is het tijdstip waarop een ter inschri... */
   boolean tekeningingeschreven  /* Tekening ingeschreven geeft aan dat er is sprake van een appa... */
   varchar(255) identificatie  /* Identificatie is een door het Kadaster toegekend landelijk un... */
}
class node1 {
   varchar(255) aard  /* Aanduiding aard stukdeel is een aanduiding voor de aard van e... */
   numeric(9) bedragtransactiesomlevering  /* Bedrag transactiesom levering is het in een ter inschrijving ... */
   date datumkenbaarheidpb  /* DatumKenbaarheid is de datum waarop een ter inschrijving aang... */
   varchar(255) deelvan  /* Referentie naar het stuk waarvan dit deel uitmaakt. */
   varchar(255) identificatie  /* Identificatie is een door het Kadaster toegekend landelijk un... */
}

node22  -->  node23 : betreft:identificatie
node22  -->  node27 : heeft:identificatie
node15  -->  node27 : beperkt:identificatie
node15  -->  node13 : leidttot:identificatie
node9  -->  node27 : onroerendezaak:identificatie
node4  -->  node23 : woonlocatie:identificatie
node4  -->  node23 : postlocatie:identificatie
node13  -->  node16 : bevoegdgezag:identificatie
node13  -->  node1 : isgebaseerdop:identificatie
publiekrechtelijkebeperking_archief  -->  node1 : isgebaseerdop:identificatie
node19  -->  node6 : betrokkenpartner:identificatie
node19  -->  node16 : betrokkensamenwerkingsverband:identificatie
node19  -->  node16 : heeftverenigingvaneigenaren:identificatie
node19  -->  node16 : betrokkengorzenenaanwassen:identificatie
node19  -->  node27 : rustop:identificatie
node19  -->  node27 : heefthoofdzaak:identificatie
node19  -->  node27 : aantekeningkadastraalobject:identificatie
node19  -->  node4 : betrokkenpersoon:identificatie
node19  -->  node4 : tennamevan:identificatie
node19  -->  node19 : isontstaanuit:identificatie
node19  -->  node19 : isbetrokkenbij:identificatie
node19  -->  node19 : geldtvoor:identificatie
node19  -->  node19 : betreft:identificatie
node19  -->  node19 : isbestemdtot:identificatie
node19  -->  node19 : van:identificatie
node19  -->  node1 : isgebaseerdop2:identificatie
node19  -->  node1 : isgebaseerdop:identificatie
node11  -->  node19 : aantekening:identificatie
node11  -->  node19 : tenaamstelling:identificatie
recht_archief  -->  node1 : isgebaseerdop:identificatie
recht_archief  -->  node1 : isgebaseerdop2:identificatie
node10  -->  node19 : isbelastmet:identificatie
node10  -->  node19 : zakelijkrecht:identificatie
node7  -->  node19 : zakelijkrecht:identificatie
node1  -->  node3 : deelvan:identificatie
