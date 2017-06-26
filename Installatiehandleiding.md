# Introductie
In dit hoofdstuk staan de installatieinstructies voor de BRMO. Uitgangspunt hierbij is dat het operating systeem en de database al geinstalleerd zijn.
Bij het daadwerkelijk doen van de installatie wordt ook vaak een scherm-voor-scherm installatiehandleiding gemaakt. Een voorbeeld hiervan is los beschikbaar.

# Configuraties
De webapplicatie BRMO-service combineert een aantal functies: ophalen van berichten en verwerken van de berichten in een database. In bepaalde gevallen kunnen deze functies vanuit één instantie gebruikt worden, maar bij andere configuraties worden twee instanties ingezet, waarbij telkens een deel van de functies wordt geactiveerd.

In het volgende plaatje staan de meest logische configuraties.
![configuratie](https://github.com/B3Partners/brmo/blob/master/docs/images/brmo_topologie_alt_abcd.png)
Alle configuraties hebben de volgende gemeenschappelijke kenmerken.
De pijlen tussen de componenten geven aan vanuit welke component de communicatie wordt gestart;
De data uit de basisregistraties wordt verzameld in één database op het LAN;
Deze database wordt ontsloten door een server met GIS en SOAP services;
De berichten worden via een push of pull mechanisme en via de cloud/internet opgehaald bij de landelijke voorzieningen.

 - **A** Dit is de meest eenvoudige configuratie. De BRMO-service staat in de DMZ en is endpoint voor pushmechanismen (bv BAG mutaties), maar initieert ook communicatie voor pullmechanismen (bv. BRK mutaties). De BRMO-service schrijft de resultaten zelf in de database op het LAN.
 - **B** Bij deze configuratie wordt een isolatie gecreëerd doordat twee instanties van de BRMO-service worden geïnstalleerd. De instantie in de DMZ zorgt voor de communicatie met de landelijke voorziening via zowel push- als pullmechanismen. De ontvangen berichten worden op een fileserver in de DMZ geplaatst. Een tweede instantie van BRMO-service staat op het LAN en haalt de berichten op van de fileserver in de DMZ. Deze BRMO-service schrijft de resultaten dan weer in de database op het LAN.
 - **C** Bij deze configuratie wordt een ESB ingezet voor de distributie van de berichten. Er zijn weer twee instanties van BRMO-service, maar in plaats van een fileserver wordt nu de ESB ingezet. Deze ESB ontvangt de berichten van de BRMO-service in de DMZ en levert deze af bij de BRMO-service op het LAN.  Deze BRMO-service schrijft de resultaten dan weer in de database op het LAN. Vanzelfsprekend kunnen ook andere applicaties de berichten van de ESB afnemen.
 - **D** Bij deze configuratie ligt de verantwoordelijkheid voor het ophalen van de berichten volledig bij de ESB. Deze functie van BRMO-service wordt niet gebruikt. De ESB levert de berichten af bij de BRMO-service op het LAN. Deze BRMO-service schrijft de resultaten dan weer in de database op het LAN.

# Databaseserver installatie [Postgresql]
* Aanmaken postgresql gebruiker “brmo” met hetzelfde wachtwoord
* Aanmaken databases “brmo_staging”, “brmo_rsgb”, "rsgbbgt", "topnl" met owner “brmo”
* Postgis extensie installeren op “rsgbbgt” database via SQL (als superuser):
* Postgis extensie installeren op “topnl” database via SQL (als superuser):
* Postgis extensie installeren op “brmo_rsgb” database via SQL (als superuser):
* Uitvoeren “create-brmo-persistence-postgres.sql” op brmo_staging database, `public` schema
* Uitvoeren “01_create_indexes.sql” op brmo_staging database
* Uitvoeren “02_insert_default_user.sql” op brmo_staging database
* Uitvoeren eventuele andere scripts in de db-map (let op juiste db-versie)
* In de staging database staan ook inloggegevens voor toegang tot “brmo-service” webapplicatie in de “gebruiker_” tabel. Het wachtwoord is met SHA-1 gehashed. Dit kan je wijzigen in een ander wachtwoord door in een terminal “echo -n <nieuw wachtwoord> |sha1sum” te typen en de hash te updaten in de tabel. Het standaard account is gebruiker “brmo” met hetzelfde wachtwoord.
* Als superuser uitvoeren op de “brmo_rsgb” database: “grant select on spatial_ref_sys to public;” en “grant select on geometry_columns to public;”
* Uitvoeren “datamodel_postgres.sql” als user “brmo” op “brmo_rsgb” database
* Uitvoeren “create_rsgb_bgt.sql” als user “brmo” op “rsgbbgt” database
* Uitvoeren “create_topnl.sql” als user “brmo” op “topnl” database
* Let op dat de applicatieserver moet kunnen verbinden met de databaseserver. PostgreSQL instellingen hiervoor staan in “pg_hba.conf”.

# Databaseserver installatie [Oracle]
* Aanmaken user/schema “brmo_staging” 
* Uitvoeren “create-brmo-persistence-oracle.sql” op brmo_staging schema
* Uitvoeren “01_create_indexes.sql” op brmo_staging schema
* Uitvoeren “02_insert_default_user.sql” op brmo_staging schema
* Uitvoeren “04_create_triggers_oracle.sql” op brmo_staging schema
* Uitvoeren eventuele andere scripts in de db-map (let op juiste db-versie)
* In het brmo_staging schema staan inloggegevens voor toegang tot de “brmo-service” webapplicatie in de “gebruiker_” tabel. Het wachtwoord is met SHA-1 gehashed. Dit kan je wijzigen in een ander wachtwoord door in een terminal “echo -n <nieuw wachtwoord> |sha1sum” te typen en de hash te updaten in de tabel. Het standaard account is gebruiker “brmo” met hetzelfde wachtwoord.
* Aanmaken user/schema “brmo_rsgb”
* Aanmaken user/schema “brmo_rsgbbgt” 
* Aanmaken user/schema “topnl” 
* Uitvoeren “datamodel_oracle.sql” op “brmo_rsgb” schema
* Uitvoeren “create_rsgb_bgt.sql” op “brmo_rsgbbgt” schema
* Uitvoeren “create_topnl.sql” op “topnl” schema

**NB** Het verdient de voorkeur om de (tenminste rsgb) database aan te maken met een UTF8 of UTF16 default karakterset en de `NLS_LENGTH_SEMANTICS` op `CHAR` te zetten dit zodat 2-byte characters zoals tekens met een diakriet ook in de kolommen passen. Bijvoorbeeld de verkorte straatnaam in de tabel GEM_OPENB_RMTE (zie ook [#240](https://github.com/B3Partners/brmo/issues/240)).

# Databaseserver installatie [SQL server]
* Aanmaken user/schema “brmo_staging” 
* Uitvoeren “create-brmo-persistence-oracle.sql” op brmo_staging schema
* Uitvoeren “01_create_indexes.sql” op brmo_staging schema
* Uitvoeren “02_insert_default_user.sql” op brmo_staging schema
* Uitvoeren eventuele andere scripts in de db-map (let op juiste db-versie)
* In de brmo_staging schema staan inloggegevens voor toegang tot “brmo-service” webapplicatie in de “gebruiker_” tabel. Het wachtwoord is met SHA-1 gehashed. Dit kan je wijzigen in een ander wachtwoord door in een terminal “echo -n <nieuw wachtwoord> |sha1sum” te typen en de hash te updaten in de tabel. Het standaard account is gebruiker “brmo” met hetzelfde wachtwoord.
* Aanmaken user/schema “brmo_rsgb”
* Aanmaken user/schema “topnl”
* Aanmaken user/schema “brmo_rsgbbgt” of een subschema in de brmo_rsgb database
* Uitvoeren “datamodel_sqlserver.sql” op “brmo_rsgb” schema
* Uitvoeren “create_rsgb_bgt.sql” op “brmo_rsgbbgt” schema
* Uitvoeren “create_topnl” op “brmo_rsgbbgt” schema

Als er een BGT subschema wordt gebruikt in SQL server (niet `dbo` waarin rsgb zit) dan moet dat met een andere dan de reguliere rsgb gebruiker worden benaderd welk dat schema als default heeft ingesteld staan, dit omdat de jDTS driver geen schema selectie ondersteund.

**NB** Als de scripts in MS SQL Server Management Studio of de commandline `sqlcmd` worden gedraaid dan dient de optie quoted identifier optie te worden gebruikt `SET QUOTED_IDENTIFIER ON` of `-I`) omdat er anders geen ruimtelijke indexen kunnen worden gemaakt.

# Let op!

Bij gebruik van bepaalde SQL-tools, zoals Toad of sqlplus (maar bijvoorbeeld niet DbVisualiser) worden tekens als & of %, zelfs als deze in een tekenreeks waarde staan, aangezien als query parameter. In het datamodel_oracle.sql script staan INSERT statements voor de tabellen 'wijk' en 'buurt' met & tekens. Zet bij het gebruik van deze tools dan bovenaan het script de regel:

`SET DEFINE OFF;`

# Applicatieserver installatie
Het is het handigst om de webapplicaties voor de BRMO in een aparte Tomcat instantie te installeren die alleen voor de BRMO wordt gebruikt. Indien de applicatieserver al voor andere applicaties een Tomcat installatie heeft kan dit door Tomcat opnieuw te installeren en andere poorten en een andere service naam te kiezen. Let op dat je bij het installeren van Tomcat expliciet “Start service on startup” (oid) moet aanvinken. 

Op de server is deze instantie met de volgende configuratie geïnstalleerd (admin wachtwoord “brmo”):

# Configureren JavaMail resource

Voor het versturen van mail voor bijvoorbeeld de [[MailRapportage]] dient JavaMail te worden geïnstalleerd en geconfigureerd in Tomcat.

In de `server.xml` dient een resource te worden toegevoegd met de naam "mail/session" met daarin de mail configuratie (na “\<GlobalNamingResources\>”):
```
          <Resource name="mail/session"
                    auth="Container"
                    type="javax.mail.Session"
                    mail.smtp.host="<smtp server voor domein>"
                    mail.from="brmo-no-reply@<fq-domein>"
          />
```

Tevens die de JavaMail API library in de tomcat lib directory te worden gezet (download de meest recente .jar file versie via [Maven central](https://search.maven.org/#search%7Cgav%7C1%7Cg%3A%22com.sun.mail%22%20AND%20a%3A%22javax.mail%22))  - op  moment van schrijven [1.5.6](https://search.maven.org/remotecontent?filepath=com/sun/mail/javax.mail/1.5.6/javax.mail-1.5.6.jar).

Voor meer informatie zie: 
* http://tomcat.apache.org/tomcat-8.0-doc/jndi-resources-howto.html#JavaMail_Sessions
* https://java.net/projects/javamail/pages/Home

# Configureren JNDI data sources
Open Notepad als Administrator en open server.xml van de BRMO Tomcat instantie. Voeg na “\<GlobalNamingResources\>” de configuratieregels voor de JNDI data sources toe met de juiste connectiegegevens (gebruikersnaam/wachtwoord, database naam en hostname). 

**NB** Er zijn verschillen in syntax tussen verschillende versies van Tomcat; oa. de `maxActive` optie is in nieuwere versies van Tomcat vervangen door `maxTotal` en `maxWait` door `maxWaitMillis` zie verder: 
* https://tomcat.apache.org/tomcat-8.5-doc/jndi-datasource-examples-howto.html
* https://tomcat.apache.org/tomcat-8.0-doc/jndi-datasource-examples-howto.html
* https://tomcat.apache.org/tomcat-7.0-doc/jndi-datasource-examples-howto.html

### Voor PostgreSQL

Download van http://jdbc.postgresql.org/ de laatste JDBC (42.0.0 JDBC 42) driver. Plaats het JAR bestand in de “lib” subdirectory van de installatiedirectory van de BRMO Tomcat instantie.
```
    <Resource name="jdbc/brmo/staging"
        auth="Container"
        type="javax.sql.DataSource"
        username="staging"
        password="**"
        driverClassName="org.postgresql.Driver"
        url="jdbc:postgresql://hostname/staging"
        maxTotal="40"
        validationQuery="select 1"
        timeBetweenEvictionRunsMillis="30000"
        minEvictableIdleTimeMillis="5000"
        testOnBorrow="true"
    />
    <Resource name="jdbc/brmo/rsgb"
        auth="Container"
        type="javax.sql.DataSource"
        username="rsgb"
        password="**"
        driverClassName="org.postgresql.Driver"
        schema="public"
        url="jdbc:postgresql://hostname/rsgb?currentSchema=public,searchpath=public"
        maxTotal="40"
        validationQuery="select 1"
        timeBetweenEvictionRunsMillis="30000"
        minEvictableIdleTimeMillis="5000"
        testOnBorrow="true"
    />

	<Resource name="jdbc/brmo/rsgbbgt"
		auth="Container"
		type="javax.sql.DataSource"
		username="rsgb"
		password="rsgb"
		schema="rsgbbgt"
		driverClassName="org.postgresql.Driver"
		url="jdbc:postgresql://hostname/rsgb?currentSchema=rsgbbgt,searchpath=rsgbbgt,public"
		maxTotal="40"
		validationQuery="select 1"
		timeBetweenEvictionRunsMillis="30000"
		minEvictableIdleTimeMillis="5000"
	/>

 <Resource name="jdbc/brmo/rsgbtopnl"
        auth="Container"
        type="javax.sql.DataSource"
        username="brmo"
        password="**"
        driverClassName="org.postgresql.Driver"
        schema="public"
        url="jdbc:postgresql://hostname/topnl"
        maxTotal="40"
        validationQuery="select 1"
        timeBetweenEvictionRunsMillis="30000"
        minEvictableIdleTimeMillis="5000"
        testOnBorrow="true"
    />

```

### Voor Oracle

Voor Oracle wordt de JDBC Thin Driver gebruikt. Daarom is geen Oracle client installatie nodig. Plaats ojdbc7.jar in de “lib” subdirectory van de installatiedirectory van de BRMO Tomcat instantie. Let op dat de laatste versie van de driver gebruikt wordt.
```
    <Resource name="jdbc/brmo/staging"
        auth="Container"
        type="javax.sql.DataSource"
        driverClassName="oracle.driver.OracleDriver"
        url="jdbc:oracle:thin:@hostname:1521:orcl"
        username="brmo_staging"
        password="**"
        maxActive="100"
        maxIdle="30"
        maxWait="8000"
        validationQuery="select 1 from dual"
        timeBetweenEvictionRunsMillis="30000"
        minEvictableIdleTimeMillis="5000"
        testOnBorrow="true"
    />
    <Resource name="jdbc/brmo/rsgb"
        auth="Container"
        type="javax.sql.DataSource"
        driverClassName="oracle.driver.OracleDriver"
        url="jdbc:oracle:thin:@hostname:1521:orcl"
        username="brmo_rsgb"
        password="**"
        maxActive="100"
        maxIdle="30"
        maxWait="8000"
        validationQuery="select 1 from dual"
        timeBetweenEvictionRunsMillis="30000"
        minEvictableIdleTimeMillis="5000"
        testOnBorrow="true"
    />
    <Resource name="jdbc/brmo/rsgbbgt"
        auth="Container"
        type="javax.sql.DataSource"
        driverClassName="oracle.driver.OracleDriver"
        url="jdbc:oracle:thin:@hostname:1521:orcl"
        username="brmo_rsgbbgt"
        password="**"
        maxActive="100"
        maxIdle="30"
        maxWait="8000"
        validationQuery="select 1 from dual"
        timeBetweenEvictionRunsMillis="30000"
        minEvictableIdleTimeMillis="5000"
        testOnBorrow="true"
    />
    <Resource name="jdbc/brmo/rsgbtopnl"
        auth="Container"
        type="javax.sql.DataSource"
        driverClassName="oracle.driver.OracleDriver"
        url="jdbc:oracle:thin:@hostname:1521:orcl"
        username="brmo_rsgbtopnl"
        password="**"
        maxActive="100"
        maxIdle="30"
        maxWait="8000"
        validationQuery="select 1 from dual"
        timeBetweenEvictionRunsMillis="30000"
        minEvictableIdleTimeMillis="5000"
        testOnBorrow="true"
    />
    
```

### MS SQL server

Voor SQL server wordt de jDTS driver gebruikt.

```
<Resource name="jdbc/brmo/staging"
        auth="Container"
        type="javax.sql.DataSource"
        username="XXXX"
        password="XXXX"
        driverClassName="net.sourceforge.jtds.jdbc.Driver"
        url="jdbc:jtds:sqlserver://HOSTNAME:1433/staging;instance=oltp"
        maxActive="40"
        validationQuery="select 1"
        timeBetweenEvictionRunsMillis="30000"
        minEvictableIdleTimeMillis="5000"
        testOnBorrow="true"
    />
    <Resource name="jdbc/brmo/rsgb"
        auth="Container"
        type="javax.sql.DataSource"
        username="XXXX"
        password="XXXX"
        driverClassName="net.sourceforge.jtds.jdbc.Driver"
        url="jdbc:jtds:sqlserver://HOSTNAME:1433/rsgb;instance=INSTANCE"
        maxActive="40"
        validationQuery="select 1"
        timeBetweenEvictionRunsMillis="30000"
        minEvictableIdleTimeMillis="5000"
        testOnBorrow="true"
    />
    <Resource name="jdbc/brmo/rsgbbgt"
        auth="Container"
        type="javax.sql.DataSource"
        username="XXXX"
        password="XXXX"
        driverClassName="net.sourceforge.jtds.jdbc.Driver"
        url="jdbc:jtds:sqlserver://HOSTNAME:1433/rsgb;instance=INSTANCE"
        maxActive="40"
        validationQuery="select 1"
        timeBetweenEvictionRunsMillis="30000"
        minEvictableIdleTimeMillis="5000"
        testOnBorrow="true"
    />
    <Resource name="jdbc/brmo/rsgbtopnl"
        auth="Container"
        type="javax.sql.DataSource"
        username="brmo"
        password="XXXX"
        driverClassName="net.sourceforge.jtds.jdbc.Driver"
        url="jdbc:jtds:sqlserver://HOSTNAME:1433/rsgb;instance=INSTANCE"
        maxActive="40"
        validationQuery="select 1"
        timeBetweenEvictionRunsMillis="30000"
        minEvictableIdleTimeMillis="5000"
        testOnBorrow="true"
    />
```

Zie [deze pagina](http://tomcat.apache.org/tomcat-8.0-doc/jndi-resources-howto.html#JDBC_Data_Sources) voor de Tomcat documentatie.

# Configureren geheugeninstellingen Tomcat
Voor de goede werking van de BRMO wordt geadviseerd minimaal 2GB RAM toe te wijzen aan Tomcat. Dit is in de service instellingen op de “Java” tab in te stellen.

Hierna de Tomcat instantie herstarten.

# Deployen webapplicatie
Deploy de “brmo-service.war” door deze te kopiëren naar de “webapps” directory. Controleer in de “logs” directory in het “brmo-service.log” bestand of er geen fouten optreden en of de applicatie werkt (http://localhost:8080/brmo-service/).

# Inladen beginstand basisregistraties
## BAG -via ETL
Voor de BAG kan de BRMO RSGB database gevuld worden via de ETL-tool van B3Partners (DataStoreLinker) indien een organisatie zelf bronhouder is van de BAG of de BAG al in een database beschikbaar heeft.

## BAG -via NLExtract
Indien er nog geen BAG database aanwezig is kan de beginstand worden ingeladen door een BAG Extract te bestellen bij het Kadaster. 

Een alternatief is ook beschikbaar. Vanwege Europese INSPIRE-wetgeving wordt de BAG ook gepubliceerd via de volgende link: http://geodata.nationaalgeoregister.nl/inspireadressen/atom/inspireadresse n.xml
In deze Atom-feed staat een link om de BAG te downloaden (inspireadressen.zip). Let op: dit bestand is ongeveer 1GB groot. 

In de BRMO wordt de Open-Source tool NLExtract gebruikt om de BAG in te laden in een PostgreSQL database en de DataStoreLinker om deze in de RSGB in te laden. Deze eenmalige actie kan naar keuze ook door B3Partners worden uitgevoerd en het resultaat als PostgreSQL database-dump worden opgeleverd. Dit is de meest efficiënte manier om de BAG in te laden in de BMRO omgeving.

## BAG en BRK - mutaties
Mutaties kunnen worden verstuurd naar de brmo-service webapp. Deze moet dus via Internet bereikbaar zijn om de mutaties te ontvangen. De service verwacht deze als een HTTP POST op http://<adres-vanserver>:<poort>/brmo-service/post/bag (of brk)

## BGT laden
Op dit moment wordt het [laden van BGT in GML Light formaat ondersteund](BGT-laden).

# Geoserver
Zie www.geoserver.org. Download de “Web Archive (war) for servlet containers.” en deploy deze. http://docs.geoserver.org/stable/en/user/installation/war.html
De applicatie is getest met GeoServer 2.8.1.

* Kopieer geoserver.war naar de webapps directory
* Kopieer de inhoud van webapps/geoserver/data naar E:\Software\geoserver_data
* Zet de environment variabele GEOSERVER_DATA_DIR naar E:\Software/geoserver_data , zie http://docs.geoserver.org/stable/en/user/datadirectory/data-dir-setting.html
* Herstart Tomcat.

# ArcGIS op PostgreSQL
Het is mogelijk om ArcGIS REST services te maken op de BRMO tabellen bij toepassing van Oracle en PostgreSQL.
Hier wordt een overzicht gegeven van de versies van PostgreSQL (met PostGIS 2.0) welke ondersteund worden bij de recente versies van ArcGIS:
* ArcGIS 10.1 SP1 ondersteunt PostgreSQL 9.1.3
* ArcGIS 10.2 ondersteunt PostgreSQL 9.2.2
* ArcGIS 10.3 ondersteunt PostgreSQL 9.3.5

Voor een uitgebreide database als de BRMO is de beschikbaarheid van materialized view erg fijn. Dit wordt vanaf PostgreSQL 9.3 ondersteund; hiervoor is dus ArcGIS 10.3 nodig.
