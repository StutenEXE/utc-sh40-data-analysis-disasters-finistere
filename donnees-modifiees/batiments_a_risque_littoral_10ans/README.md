# Documentation Couche `batiments_a_risque_littoral_10ans`

## `batiments_a_risque_littoral_10ans`

|Information|Valeur|
|-|-|
|Nom|batiments_a_risque_littoral_10ans|
|Auteur(s)| Bidaux Alexandre & Valakou Quentin|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|
|Traitements faits sur la couche|1. Selection de tous les polygones de la couche [BATIMENT](#batiment) disjoints de la couche [terrain_couvert_par_littoral_dans_10ans](#terrain_couvert_par_littoral_dans_10ans) <br> 2. Inversion de cette sélection <br> 3. Export des attributs sélectionnés dans une couche <br> 4. Récupération des centroïdes de cette couche |

## Données de référence

### BATIMENT

|Information|Valeur|
|-|-|
|Nom|BATIMENT|
|Source|[BDTOPO/BATI (Finistère)](https://geoservices.ign.fr/bdtopo)|
|Auteur(s)|IGN (Institut national de l'information Géographique et Forestière)|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|

### terrain_couvert_par_littoral_dans_10ans

|Information|Valeur|
|-|-|
|Nom|terrain_couvert_par_littoral_dans_10ans|
|Source|[sh40-finistere](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/terrain_couvert_par_littoral_dans_10ans)|
|Auteur(s)| Bidaux Alexandre & Valakou Quentin|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|
