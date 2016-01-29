De pagina beschrijft de procesflow van het laadproces. Dit is voor mutaties en stand in principe het zelfde, maar voor standleveringen worden een aantal controles overgeslagen omdat deze niet nodig zijn en het proces versnellen.

Voor een instructie hoe de stand- en mutatieleveringen in de praktijk via de BRMO verlopen, zie de volgende links:
* [Instructies voor laden van een standlevering](https://github.com/B3Partners/brmo/wiki/Standleveringen-laden-in-de-BRMO)
* [Instructies voor laden van mutaties](https://github.com/B3Partners/brmo/wiki/Mutaties-laden-in-de-BRMO)

### Procesflow
In de volgende figuur staat de procesflow van de verwerking van berichten beschreven. Dit is achtergrondinformatie voor diegene die meer details willen weten aangaande het onderliggende proces.

![laadproces](https://github.com/B3Partners/brmo/blob/master/docs/images/brmo_proces_2.png)

Enige belangrijke beslismomenten in de flow zijn de volgende:
* Is data authentiek of comfort?
* Wordt bestaande data geüpdatet?

Voor de verwerking van een nieuw bericht wordt eerst gecontroleerd of er al een oud bericht bestaat voor het zelfde object. In geval van authentieke data wordt de informatie dan geüpdatet en wordt het oude bericht in het archief geplaatst. In geval van comfort data wordt de informatie eenvoudigweg overschreven.

Zowel authentieke informatie als comfort data wordt in de zelfde tabellen opgeslagen. In een speciale metadata tabel wordt bijgehouden welke data comfort is, zodat de gebruiker dit later altijd kan vaststellen. Indien een bepaald object eerst als comfort data is opgenomen en later komt de authentieke variant binnen. Dan wordt de informatie geüpdatet en de verwijzing in de metadata tabel voor comfort data verwijderd.