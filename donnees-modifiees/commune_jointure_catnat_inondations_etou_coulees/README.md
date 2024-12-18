# Documentation Couche `commune_jointure_nbre_catnat_inondations_etou_coulees`

## `commune_jointure_nbre_catnat_inondations_etou_coulees`

|Information|Valeur|
|-|-|
|Nom|commune_jointure_catnat_inondations_etou_coulees|
|Auteur(s)| Bidaux Alexandre & Valakou Quentin|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|
|Traitements faits sur la couche| 1. Jointure totale entre les centroïdes de [Commune](#Commune) et [catnat_gaspar](#catnat_gaspar) <br> 2. Filtre dans cette jointure des points représentant une catastrophe identifiées par le numéro 54 (inondatios et/ou coulées de boue) <br> 3. Compte du nombre de points par polygone entre la couche de points filtrée et [Commune](#commune) <br> 4. Récuprération des centroïde de cette dernière couche générée|
## Données de référence

### Commune

|Information|Valeur|
|-|-|
|Nom|COMMUNE|
|Source|[BDTOPO/ADMINISTRATIF (Finistère)](https://geoservices.ign.fr/bdtopo)|
|Auteur(s)|IGN (Institut national de l'information Géographique et Forestière)|
|Format|SHP| 
|Système de projection|Lambert-93 (ESPG:2154)|


### catnat_gaspar

|Information|Valeur|
|-|-|
|Nom|catnat_gaspar|
|Source|[GASPAR sur data.gouv](https://www.data.gouv.fr/fr/datasets/base-nationale-de-gestion-assistee-des-procedures-administratives-relatives-aux-risques-gaspar/#/information)|
|Auteur(s)|Ministère de la transition écologique|
|Format|CSV| 
|Système de projection|Aucun|
