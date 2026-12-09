# Base de prospection scorée : PME du bassin de vie de Lorient

Projet de data analyse réalisé dans le cadre de mon Mastère Big Data (MyDigitalSchool).
Objectif : aider une équipe commerciale à **évaluer le potentiel « Pros » sur Lorient** et à produire
un **fichier de prospection scoré** à partir de données publiques (INSEE, SIRENE).

> Ce dépôt reproduit en Python la démarche que j'avais d'abord réalisée avec Power Query, Géoptis et Excel.
> Les résultats chiffrés dépendent des fichiers SIRENE téléchargés à la date d'exécution.

## Problématique

Comment repérer, parmi toutes les entreprises d'un territoire, celles qu'il est le plus pertinent de
démarcher en priorité pour une agence ?

## Données (toutes publiques)

| Source | Usage |
|---|---|
| [SIRENE (INSEE), diffusion open data](https://www.sirene.fr/sirene/public/creation-fichier) | Établissements actifs, départements 29 et 56 |
| [Bassins de vie (INSEE)](https://www.insee.fr/fr/information/6676988) | Communes du bassin de vie de Lorient |
| [Catégories juridiques (INSEE)](https://www.insee.fr/fr/information/2028129) | Intitulés des catégories juridiques |
| [Nomenclature d'activités NAF (INSEE)](https://www.insee.fr/fr/information/2120875) | Secteur d'activité (sections A à U) |

## Méthode

1. **Base brute** : établissements actifs, Finistère et Morbihan (option `SIEGES_SEULEMENT` dans le notebook).
2. **Sélection géographique** : on ne garde que les communes du bassin de vie de Lorient.
3. **Adresses** : concaténation numéro + type de voie + libellé de voie ; suppression des lignes sans coordonnées Lambert (vides ou « ND »).
4. **Enrichissement** : catégorie juridique et secteur d'activité (section NAF, niveau 1).
5. **Nettoyage** : PME uniquement (ou catégorie vide) ; exclusion des secteurs non ciblés (A, B, C, D, E, F, O, P, R, T, U).
6. **Géocodage** : Lambert 93 → longitude/latitude (`pyproj`), puis **distance à vol d'oiseau** à l'agence de Lorient centre (formule de haversine).
7. **Scoring** :
   - `SCORE1_500` = 1 si l'entreprise est à moins de 500 m d'une agence ;
   - `ScoreCategorieJuridiq` = 1 si entreprise individuelle (catégorie juridique INSEE 1000) ;
   - `SCORE_Prio` = 1 si les deux conditions précédentes sont réunies ;
   - `SCORE_Total` = `SCORE1_500` + `SCORE_Prio`.
8. **Résultat** : retrait des clients existants (jointure sur le SIRET sur 14 chiffres, complété par des zéros si besoin) puis export du fichier scoré et d'une carte.

## Utilisation

```bash
pip install -r requirements.txt
jupyter notebook prospection_lorient.ipynb
```

1. Télécharge `StockEtablissement_utf8.csv` et `StockUniteLegale_utf8.csv` (SIRENE) et le fichier Excel des bassins de vie (INSEE).
2. Place-les dans le dossier `data/`.
3. Ouvre le notebook `prospection_lorient.ipynb` et exécute toutes les cellules.

Les gros fichiers SIRENE sont lus par morceaux : le notebook ne garde que les établissements actifs du bassin de vie de Lorient.
Pour retirer des clients existants, indique un CSV avec une colonne `SIRET` dans `FICHIER_CLIENTS`.

Fichiers produits dans `output/` : `prospects_lorient_scores.csv`, `synthese_etapes.csv`, `carte_prospects.png`.

## Hypothèses et limites

- Les coordonnées de l'agence (`AGENCE_LAT`, `AGENCE_LON` dans le notebook) sont celles de la base de travail d'origine.
- Le score est volontairement simple et transparent ; il ne tient pas compte du chiffre d'affaires, de l'effectif ni de la concurrence.
- Les distances sont à vol d'oiseau, pas en temps de trajet.
- Les SIRET manquants de chiffres sont complétés par des zéros à gauche (cause fréquente de jointures ratées).

## Résultats

À compléter après exécution sur les vrais fichiers : nombre d'établissements à chaque étape
(`synthese_etapes.csv`), nombre de prospects prioritaires, carte.

## Compétences mobilisées

Python (pandas, pyproj, matplotlib) · données publiques INSEE/SIRENE · géocodage · calcul de distances · scoring · qualité des données.
