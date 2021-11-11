# BAG 2.0 laden

De BAG 2.0 wordt in een apart schema ingeladen. Voor Oracle betekent een apart schema een aparte database-gebruiker. Voor PostgreSQL wordt automatisch een schema genaamd `bag` gemaakt.

## Database configuratie

De BAG 2.0 wordt via een aparte JNDI resource geladen. Deze moet dus geconfigureerd worden in `conf/server.xml` van Tomcat.

### PostgreSQL

De JNDI resource moet `jdbc/brmo/rsgbbag` heten, maar kan verder exact hetzelfde zijn als `jdbc/brmo/rsgb`, aangezien automatisch het schema `bag` wordt aangemaakt waarin de BAG 2.0 wordt ingeladen. Als je de BAG 2.0 in een aparte database wil laden is ook mogelijk om andere database-verbindingsgegevens op te geven. Voorbeeld:

```
<Resource name="jdbc/brmo/rsgbbag"
        auth="Container"
        type="javax.sql.DataSource"
        username="brmo"
        password="****"
        driverClassName="org.postgresql.Driver"
        url="jdbc:postgresql://HOSTNAME/brmo_rsgb"
        maxTotal="40"
        validationQuery="select 1"
        timeBetweenEvictionRunsMillis="30000"
        minEvictableIdleTimeMillis="5000"
        testOnBorrow="true"
/>
```

### Oracle

Aangezien een apart schema in Oracle betekent dat een aparte gebruiker moet worden aangemaakt, moet als `SYSDBA` een eigen gebruiker voor de BAG aangemaakt worden. Deze gebruikersnaam moet voor de duidelijkheid de tekst "BAG" bevatten, zodat niet per ongeluk de tabellen in het RSGB schema overschreven worden. De gebruiker moet voldoende quota en rechten hebben, zie onder. Het is wel mogelijk om een gebruiker als `C##BAG` aan te maken, bijvoorbeeld:

```
sqlplus -l system/****@//HOSTNAME:1521/orcl
create user c##bag identified by bag default tablespace users temporary tablespace temp;
alter user c##bag quota unlimited on users;
grant connect, resource, create view to c##bag;
alter user c##bag default role connect, resource;
```
En in `conf/server.xml` van Tomcat:
```
<Resource name="jdbc/brmo/rsgbbag"
        auth="Container"
        type="javax.sql.DataSource"
        driverClassName="oracle.jdbc.OracleDriver"
        url="jdbc:oracle:thin:@HOSTNAME:1521:orcl"
        username="c##bag"
        password="****"
        maxTotal="100"
        maxIdle="30"
        maxWaitMillis="8000"
        validationQuery="select 1 from dual"
        timeBetweenEvictionRunsMillis="30000"
        minEvictableIdleTimeMillis="5000"
        testOnBorrow="true"
/>
```

## Inladen via de BRMO service

Klik op het menu "Bestand inladen" en dan onderaan op de link om een BAG 2.0 bestand in te laden. Gebruik niet de formulieren op de "Bestand inladen" pagina zelf.

De aparte "BAG 2.0 bestand inladen" pagina geeft verder uitleg.