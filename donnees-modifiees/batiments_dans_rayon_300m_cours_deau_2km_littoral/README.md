# Documentation Couche `batiments_dans_un_rayon_300m_cours_deau_2km_littoral`

## `batiments_dans_un_rayon_300m_cours_deau_2km_littoral`

|Information|Valeur|
|-|-|
|Nom|batiments_dans_un_rayon_300m_cours_deau_2km_littoral|
|Auteur(s)| Bidaux Alexandre & Valakou Quentin|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|
|Traitements faits sur la couche|1. Selection de tous les polygones de la couche [BATIMENT](#BATIMENT) disjoint de la couche [zone_300m_cours_deau_2km_littoral](#zone_300m_cours_d_eau_5-6) <br> 2. Exportation de l'inverse de cette sélection en une nouvelle couche|

> **Remarque :** Pour obtenir ces bâtiments sous forme de points, nous avons en plus récupéré les centroïdes des polygones de la couche `batiments_dans_un_rayon_300m_cours_deau_2km_littoral` et extrait la couche générée. On garde ces bâtiments sous forme de polygone pour permettre de calculer la surface à risque dans chaque commune.

## Données de référence

### BATIMENT

|Information|Valeur|
|-|-|
|Nom|BATIMENT|
|Source|[BDTOPO/BATI (Finistère)](https://geoservices.ign.fr/bdtopo)|
|Auteur(s)|IGN (Institut national de l'information Géographique et Forestière)|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|

### zone_300m_cours_deau_2km_littoral

|Information|Valeur|
|-|-|
|Nom|zone_300m_cours_deau_2km_littoral|
|Source|[sh40-finistere](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/zone_300m_cours_deau_2km_littoral)|
|Auteur(s)| Bidaux Alexandre & Valakou Quentin|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|
