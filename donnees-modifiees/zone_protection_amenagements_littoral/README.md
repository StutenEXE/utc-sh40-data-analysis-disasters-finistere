# Documentation Couche `zone_protection_amenagements_littoral`

## `zone_protection_amenagements_littoral`

|Information|Valeur|
|-|-|
|Nom|zone_protection_amenagements_littoral|
|Auteur(s)| Bidaux Alexandre & Valakou Quentin|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|
|Traitements faits sur la couche| 1. Filtre sur la couche [N_evolution_trait_cote_fr_epsg2154_S](#n_evolution_trait_cote_fr_epsg2154_s) des côtes ayant un aménagement <br> 2. Création d'une zone tampon représentant le terrain protègé par cet aménagement|

> **Remarque :** Un aménagement est une artificialisation du littoral et un aménagement n'arrête pas nécessairement le recul du trait de côte, néanmoins il le ralenti.  

## Données de référence

### N_evolution_trait_cote_fr_epsg2154_S

|Information|Valeur|
|-|-|
|Nom|N_evolution_trait_cote_fr_epsg2154_S|
|Source|[Géolittoral](https://www.geolittoral.developpement-durable.gouv.fr/telechargement-en-ligne-donnees-geolittoral-a802.html)|
|Auteur(s)|[Cerema](https://www.cerema.fr/fr)|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|

