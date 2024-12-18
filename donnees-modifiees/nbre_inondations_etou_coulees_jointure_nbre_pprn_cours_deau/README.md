# Documentation Couche `nbre_inondations_etou_coulees_jointure_nbre_pprn_cours_deau`

## `nbre_inondations_etou_coulees_jointure_nbre_pprn_cours_deau`

|Information|Valeur|
|-|-|
|Nom|nbre_inondations_etou_coulees_jointure_nbre_pprn_cours_deau|
|Auteur(s)| Bidaux Alexandre & Valakou Quentin|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|
|Traitements faits sur la couche| 1. Jointure totale entre les centroïdes de [Commune](#commune) et les données de [pprn_gaspar](#pprn_gaspar) <br> 2. Filtre sur la couche obtenue pour ne garder que les points avec un PPRN traitant d'inondation (n°140), de recul du trait de cote (n°153), de crue/debordement lent du cours d'eau (n°180) ou de submersion marine (n°286) <br> 3. Compte du nombre de points dans les polygones de [Commune](#commune) et récupération des centroïdes pour obtenir des points|

## Données de référence

### Commune

|Information|Valeur|
|-|-|
|Nom|COMMUNE|
|Source|[BDTOPO/ADMINISTRATIF (Finistère)](https://geoservices.ign.fr/bdtopo)|
|Auteur(s)|IGN (Institut national de l'information Géographique et Forestière)|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|


### pprn_gaspar

|Information|Valeur|
|-|-|
|Nom|pprn_gaspar|
|Source|[GASPAR sur data.gouv](https://www.data.gouv.fr/fr/datasets/base-nationale-de-gestion-assistee-des-procedures-administratives-relatives-aux-risques-gaspar/#/information)|
|Auteur(s)|Ministère de la transition écologique|
|Format|CSV| 
|Système de projection|Aucun|
