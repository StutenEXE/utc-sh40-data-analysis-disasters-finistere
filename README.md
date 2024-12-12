# sh40-finistere

|Information|Valeur|
|-|-|
|Auteurs|VALAKOU Quentin|
||BIDAUX Alexandre|
|Version|1.0.0|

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

## Couches crées

* [commune_jointure_nbre_catnat](https://gitlab.utc.fr/bidauxal/sh40-finistere/-/tree/main/donnees-modifiees/commune_jointure_nbre_catnat)