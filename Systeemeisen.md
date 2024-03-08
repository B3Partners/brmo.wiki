# BRMO systeemeisen

## Databases

De BRMO kan basisregistraties inladen naar de volgende databases:

| Database               | Versie                                                                                                     | Notities                                                                           |
|------------------------|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| Oracle Database        | [Door Oracle ondersteund](https://support.oracle.com/knowledge/Oracle%20Database%20Products/742060_1.html) | Geen betaalde support uitbreidingen zoals Extended Support, ULA, MDS en dergelijke, geen 23c in native compatibility|
| PostgreSQL met PostGIS | [Door PostgreSQL project ondersteund](https://www.postgresql.org/support/versioning/)                      |                                                                                    |

_zie [Security Policy](https://github.com/B3Partners/brmo/security/policy) voor exacte versies._

## Webapplicatie

De brmo-service webapplicatie is een Java webapplicatie die gedeployed kan worden op Tomcat. Ook hier geldt dat alleen
de door het [Apache Tomcat project ondersteunde](http://tomcat.apache.org/whichversion.html) versie 9 ondersteund worden.
Tomcat 10 of hoger wordt nog niet ondersteund.

### Java versie

Alleen Java 11 (LTS versie) wordt ondersteund voor versie tot 3.0.2. Vanaf versie 4.0.0 is Java 17 noodzakelijk. Java 21 zal in de toekomst ondersteund worden.
Er kan gebruik gemaakt worden van de Oracle Java maar ook open source distributies zoals
de [Adoptium Temurin](https://adoptium.net/temurin/releases/?version=17).

## Docker images

Voor een aantal basisregistraties is naast de webapplicatie ook een command-line tool als Docker image gepubliceerd:

| Basisregistratie | Docker image                                                                      | Documentatie                                                                             |
|------------------|-----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| BGT              | [bgt-loader](https://github.com/B3Partners/brmo/pkgs/container/brmo-bgt-loader)   | [Instructies](https://github.com/B3Partners/brmo/blob/master/bgt-loader/README.md)       |
| BAG              | [bag2-loader](https://github.com/B3Partners/brmo/pkgs/container/brmo-bag2-loader) | [Instructies](https://github.com/B3Partners/brmo/blob/bag2-loader/bag2-loader/README.md) |
| BRMO service     | [brmo-service](https://github.com/B3Partners/brmo/pkgs/container/brmo-service)    | [Instructies](https://github.com/B3Partners/brmo/tree/master/docker#readme)              |

De Docker tag `latest` verwijst altijd naar de laatste release. Er kunnen nieuwere versies sinds de laatste release
beschikbaar zijn onder de `snapshot` tag.

Voor Docker dient Docker Engine versie 25 of hoger gebruikt te worden, zie https://docs.docker.com/engine/release-notes/25.0/

# Besturingssystemen

Linux of Windows. Let erop dat je voor Windows mogelijk een serverlicentie nodig hebt en een ondersteunde versie
gebruikt (versie 2019 en hoger). Windows-versies die alleen met extra betaling door Microsoft worden geupdated (bijv. "Extended Support") worden niet ondersteund.

Voor Docker wordt aanbevolen Linux als host te gebruiken, voor Windows alleen versies met WSL2 ondersteuning.
