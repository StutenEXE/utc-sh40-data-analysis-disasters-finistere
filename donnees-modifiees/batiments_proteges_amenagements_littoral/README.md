# Documentation Couche `batiments_proteges_amenagements_littoral`

## `batiments_proteges_amenagements_littoral`

|Information|Valeur|
|-|-|
|Nom|batiments_proteges_amenagements_littoral|
|Auteur(s)| Bidaux Alexandre & Valakou Quentin|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|
|Traitements faits sur la couche|1. Selection de tous les polygones de la couche [BATIMENT](#batiment) disjoints de la couche [zone_protection_amenagements_littoral](#zone_protection_amenagements_littoral) <br> 2. Inversion de cette sélection <br> 3. Export des attributs sélectionnés dans une couche <br> 4. Récupération des centroïdes de cette couche |

## Données de référence

### BATIMENT

|Information|Valeur|
|-|-|
|Nom|BATIMENT|
|Source|[BDTOPO/BATI (Finistère)](https://geoservices.ign.fr/bdtopo)|
|Auteur(s)|IGN (Institut national de l'information Géographique et Forestière)|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|

### zone_protection_amenagements_littoral

|Information|Valeur|
|-|-|
|Nom|zone_protection_amenagements_littoral|
|Source|[sh40-finistere](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/zone_protection_amenagements_littoral)|
|Auteur(s)| Bidaux Alexandre & Valakou Quentin|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|
