## Oracle
Er zijn een aantal problematische jdbc drivers door Oracle gereleased; 

Te vermijden zijn in ieder geval de onderstaande versies:
Vanwege bugs in de ondersteuning van prepared statements ([issue #89](https://github.com/B3Partners/brmo/issues/89)):
  - ojdbc7 versie 12.1.0.1
  - ojdbc6 versie 12.1.0.1

Vanwege bugs in type conversie ([issue #322](https://github.com/B3Partners/brmo/issues/322)):
  - ojdbc6 versie 11.2.0.3

Stabiele resultaten zijn bereikt met:
  - ojdbc8.jar versie 12.2.0.1
  - ojdbc7 versie 12.1.0.2
  - ojdbc6 versie 12.1.0.2
  - ojdbc6 versie 11.2.0.4

Oracle heeft een compatibiliteitsmatrix gepubliceerd op: http://www.oracle.com/technetwork/database/application-development/index-099369.html

De laatste drivers zijn te downloaden via: http://www.oracle.com/technetwork/database/features/jdbc/index-091264.html

zie ook: 
  - https://github.com/B3Partners/brmo/issues/89 waar een driver testcase beschikbaar is om een probleem met prepared statements aan het licht te brengen