# sh40-finistere

|Information|Valeur|
|-|-|
|Auteurs|VALAKOU Quentin|
||BIDAUX Alexandre|
|Version|2.0.0|

## Architecture du projet

```
.
├─ cartes/                   - cartes générées
├─ donnees/                  - données externes
│  ├─ BDTOPO/                  - bd de topologie du finsitere
│  ├─ commune/                 - communes de france
│  ├─ departement/             - departements de france
│  └── gaspar_novembre_2024/   - données gaspar du 11/2024
├─ mes_donnees/        - données générées
└── projet/                  - sources du projet
   ├─ mcd/                     - mcd rendu en octobre 2024
   └── sh40-finistere.qgz      - projet QGIS
```
## MCD 

![MCD du Finistère](projet/mcd/MCDv3.1.png)

## Poster 

[Voir le PDF](https://github.com/StutenEXE/utc-sh40-data-analysis-disasters-finistere/blob/main/rendu_moodle/bidaux_alexandre_valakou_quentin_poster_SH40_A2024.pdf)

## Couches crées

* [batiments_a_risque_littoral_10ans](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/batiments_a_risque_littoral_10ans)
* [batiments_dans_rayon_300m_cours_deau_2km_littoral](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/batiments_dans_rayon_300m_cours_deau_2km_littoral)
* [batiments_proteges_amenagements_littoral](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/batiments_proteges_amenagements_littoral)
* [commune_jointure_catnat_inondations_etou_coulees](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/commune_jointure_catnat_inondations_etou_coulees)
* [commune_jointure_nbre_catnat](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/commune_jointure_nbre_catnat)
* [cours_deau_2km_littoral](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/cours_deau_2km_littoral)
* [flux_riviere_classe1](donnees-modifiees/flux_riviere_classe1/)
* [nbre_batiments_300m_cours_deau_par_commune](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/nbre_batiments_300m_cours_deau_par_commune)
* [nbre_batiments_a_risque_littoral_par_commune](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/nbre_batiments_a_risque_littoral_par_commune)
* [nbre_batiments_proteges_littoral_par_commune](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/nbre_batiments_proteges_littoral_par_commune)
* [nbre_inondations_etou_coulees_jointure_nbre_pprn_cours_deau](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/nbre_inondations_etou_coulees_jointure_nbre_pprn_cours_deau)
* [parcelle_agricoles_risques_inondation](donnees-modifiees/parcelles_agricoles_risques_inondation/)
* [terrain_couvert_par_littoral_dans_10ans](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/terrain_couvert_par_littoral_dans_10ans)
* [zone_cours_deau_classe1](donnees-modifiees/zone_300m_cours_deau_classe1/)
* [zone_300m_cours_deau_2km_littoral](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/zone_300m_cours_deau_2km_littoral)
* [zone_protection_amenagements_littoral](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/zone_protection_amenagements_littoral)


## Tableur XLXS des données

* [Ici](projet/Modele%20fiche%20evaluation%20donnees%20SH40%20Automne%202024.xlsx)
