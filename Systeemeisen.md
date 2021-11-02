# BRMO systeemeisen

## Databases

De BRMO kan basisregistraties inladen naar de volgende databases:

| Database | Versie | Notities |
| -------- | ------ | -------- |
| Oracle Database | [Door Oracle ondersteund](https://support.oracle.com/knowledge/Oracle%20Database%20Products/742060_1.html) | Geen betaalde support uitbreidingen zoals Extended Support, ULA, MDS en dergelijke
| PostgreSQL met PostGIS | [Door PostgreSQL project ondersteund](https://www.postgresql.org/support/versioning/) |

De programmatuur kan ook naar Microsoft SQL Server laden. Hier is echter momenteel geen officiele ondersteuning (meer) voor.

## Webapplicatie

De brmo-service webapplicatie is een Java webapplicatie die gedeployed kan worden op Tomcat. Ook hier geldt dat alleen de door het [Apache Tomcat project ondersteunde](http://tomcat.apache.org/whichversion.html) versies ondersteund worden. Tomcat 10 of hoger wordt nog niet ondersteund. 

### Java versie

Alleen Java 11 (LTS versie) wordt ondersteund. De volgende LTS versie, Java 17, zal in de toekomst ook ondersteund worden. Er kan gebruik gemaakt worden van de Oracle JDK maar ook open source distributies zoals die van de [Adoptium Working Group](https://adoptium.net/index.html?variant=openjdk11).

## Docker images

Voor een aantal basisregistraties is naast de webapplicatie ook een command-line tool als Docker image gepubliceerd:

| Basisregistratie | Docker image | Documentatie |
| ---------------- | --------- | ------------ |
| BGT              | [bgt-loader](https://github.com/B3Partners/brmo/pkgs/container/brmo-bgt-loader) | [Instructies](https://github.com/B3Partners/brmo/blob/master/bgt-loader/README.md)
| BAG 2.0 (nog niet gereleased)         | [bag2-loader](https://github.com/B3Partners/brmo/pkgs/container/brmo-bag2-loader) | [Instructies](https://github.com/B3Partners/brmo/blob/bag2-loader/bag2-loader/README.md)

De Docker tag `latest` verwijst altijd naar de laatste release. Er kunnen nieuwere versies sinds de laatste release beschikbaar zijn onder de `snapshot` tag.

Er is al wel een [Dockerfile beschikbaar](https://github.com/B3Partners/brmo/tree/master/docker) voor de brmo-service, deze is echter nog niet gepubliceerd naar een registry. In de toekomst zal voor de brmo-service aangeraden worden een Docker container te gebruiken voor deployment.

# Besturingssystemen

Linux of Windows. Let erop dat je voor Windows mogelijk een serverlicentie nodig hebt en een ondersteunde versie gebruikt. Windows-versies die alleen met extra betaling zijn ondersteund door Microsoft worden niet ondersteund.

Voor Docker kan je het beste Linux gebruiken of een Windows versie met WSL2 ondersteuning.
