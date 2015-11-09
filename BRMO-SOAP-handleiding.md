#BRMO-SOAP

##SOAP Algemeen
Via de brmo-soap webapplicatie kan een SOAP request worden beantwoord. Een SOAP request wordt over het algemeen door een Enterprise Service Bus (ESB) opgesteld, waarna ook het SOAP response door de ESB wordt ontvangen en eventueel na conversie wordt doorgestuurd naar een andere applicatie. Bij SOAP is dus vrijwel altijd sprake van een machine-naar-machine verbinding.
Een SOAP service wordt gedefinieerd door een WSDL. Via een WSDL kan een SOAP-client uitvinden hoe een vraag gesteld moet worden en hoe het antwoord geinterpreteerd moet worden. Voor de BRMO kan de WSDL worden opgevraagd via de volgende weblink: http://<hostnaam>/brmo-soap/GetBrkInfoImplService?wsdl.

##GetBrkInfoImplService
De GetBrkInfoImplService levert BRK informatie (inclusief BAG adres en subjecten) op basis van een of meerdere zoektermen. 

##SOAP request
Het SOAP request bevat een aantal zoektermen welke allemaal optioneel zijn. Als meerdere termen worden ingevuld dan wordt gezocht op de combinatie van beide zoektermen, dus bv postcode plus huisnummer. Hiernaast kan aangegeven worden hoe compleet het antwoord moet zijn: wel of geen adressen, wel of geen subjecten en of gevoelige informatie geleverd moet worden (BSN nummer).

     <brk:getBrkInfo>
         <!--Optional:-->
         <request adressenToevoegen="?" gevoeligeInfoOphalen="?" maxAantalResultaten="?" subjectsToevoegen="?">
            <!--Optional:-->
            <bufferLengte>?</bufferLengte>
            <!--Optional:-->
            <kadOnrndZk>
               <!--Optional:-->
               <appReVolgnummer>?</appReVolgnummer>
               <!--Optional:-->
               <gemeentecode>?</gemeentecode>
               <!--Optional:-->
               <identificatie>?</identificatie>
               <!--Optional:-->
               <perceelnummer>?</perceelnummer>
               <!--Optional:-->
               <sectie>?</sectie>
            </kadOnrndZk>
            <!--Optional:-->
            <perceelAdres>
               <!--Optional:-->
               <huisnummer>?</huisnummer>
               <!--Optional:-->
               <postcode>?</postcode>
               <!--Optional:-->
               <straatNaam>?</straatNaam>
               <!--Optional:-->
               <woonplaatsNaam>?</woonplaatsNaam>
            </perceelAdres>
            <!--Optional:-->
            <subjectNaam>?</subjectNaam>
            <!--Optional:-->
            <zoekgebied>?</zoekgebied>
         </request>
      </brk:getBrkInfo>

De meeste zoektermen spreken voor zich. In het veld Zoekgebied wordt WKT; dit is een tekstuele weergaven van een geografisch gebied. Voor een punt is het formaat: POINT(177753 576550). Er wordt uitgegaan van RD-coordinaten. Hiernaast kan een bufferlengte worden opgegeven. Hiermee wordt een cirkel met die straal om het punt berekend en alle BRK percelen binnen de cirkel worden opgezocht.


