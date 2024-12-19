# Documentation Couche `cours_deau_2km_littoral`

## `cours_deau_2km_littoral`

|Information|Valeur|
|-|-|
|Nom|cours_deau_2km_littoral|
|Auteur(s)| Bidaux Alexandre & Valakou Quentin|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|
|Traitements faits sur la couche| 1. Création d'une zone tampon de 2km autour du trait de côte <br> 2. Selection sur la couche [COURS_D_EAU](#cours_d_eau) des cours d'eau contenus dans la zone tampon de 2km |

> **Remarque :** Certains cours d'eau continuent plus loins que 2km du littoral, cela est un défaut de notre modèle. De plus, nous utilisons la couche [N_artificialisation_ouvrage_metropole_epsg2154_L](#n_artificialisation_ouvrage_metropole_epsg2154_l) pour représenter le littoral car toute les autres couches que nous avions trouvé ne prenaient pas en compte les côtes artificialisées.

## Données de référence

### N_artificialisation_ouvrage_metropole_epsg2154_L

|Information|Valeur|
|-|-|
|Nom|N_artificialisation_ouvrage_metropole_epsg2154_L|
|Source|[Géolittoral](https://www.geocatalogue.fr/geonetwork/srv/fre/catalog.search#/metadata/1cb26648-a91f-4d66-8619-80442834c5aa)|
|Auteur(s)|[Cerema](https://www.cerema.fr/fr)|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|

### COURS_D_EAU

|Information|Valeur|
|-|-|
|Nom|COURS_D_EAU|
|Source|[BDTOPO/HYDROGRAPHIE (Finistère)](https://geoservices.ign.fr/bdtopo)|
|Auteur(s)|IGN (Institut national de l'information Géographique et Forestière)|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|

