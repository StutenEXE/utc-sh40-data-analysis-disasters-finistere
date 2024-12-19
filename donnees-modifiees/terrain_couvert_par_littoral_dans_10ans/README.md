# Documentation Couche `terrain_couvert_par_littoral_dans_10ans`

## `terrain_couvert_par_littoral_dans_10ans`

|Information|Valeur|
|-|-|
|Nom|terrain_couvert_par_littoral_dans_10ans|
|Auteur(s)| Bidaux Alexandre & Valakou Quentin|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|
|Traitements faits sur la couche| 1. Filtre sur la couche [N_evolution_trait_cote_fr_epsg2154_S](#n_evolution_trait_cote_fr_epsg2154_s) des côtes dont le recul est non-nul tous les ans <br> 2. Création d'une zone tampon représentant le terrain qui aura reculé dans 10 ans|

> **Remarque :** la couche [N_evolution_trait_cote_fr_epsg2154_S](#n_evolution_trait_cote_fr_epsg2154_s) pourrait manquer de précision quand à sa délimitation du trait de côte.  

## Données de référence

### N_evolution_trait_cote_fr_epsg2154_S

|Information|Valeur|
|-|-|
|Nom|N_evolution_trait_cote_fr_epsg2154_S|
|Source|[Géolittoral](https://www.geocatalogue.fr/geonetwork/srv/fre/catalog.search#/metadata/43746f84-6577-4e97-bd8b-1436532ed4b2)|
|Auteur(s)|[Cerema](https://www.cerema.fr/fr)|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|

