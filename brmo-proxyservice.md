# Installatie en configuratie van de brmo-proxyservice

De brmo-proxyservice.war uit de release zip nemen;

## berichten opslaan
In de `web.xml` daarvan bij de "BRK_file" resp. "BAG_file" servlet  de directory opgeven waar de bestanden terecht moeten komen; de default is `/var/opt/brmo/brk/` resp. `/var/opt/brmo/bag/` ("save_dir" init-param) en de war file met de aangepaste web.xml erin in de tomcat webapps directory neerzetten. 


## berichten doorsturen
Pas de urls voor de brmo-service endpoint ("proxy_for_url" init-param) aan en wissel de servlet mapping(s) om in de `web.xml` "BRK_file" wordt "BRK_proxy" resp. "BAG_file" wordt "BAG_proxy" (de url-pattern blijft hetzelfde). De war file met de aangepaste web.xml erin in de tomcat webapps directory neerzetten. 

## test

De brmo-proxyservice maakt een logfile aan in ${catalina.base}/logs/brmo-proxy-service.log

Met `curl` kun je evt. kijken of ie het doet, bijvoorbeeld `curl -X POST -H "Content-Type: application/xml" http://..../brmo-proxyservice/post/brk  -d  @'/pad/naar/dummy.xml'` dan krijg je een bestandje met de inhoud van dummy.xml in de `save_dir` en met als bestandsnaam het tijdstip van posten.