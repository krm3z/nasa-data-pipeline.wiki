# Architecture du pipeline

> Partie réalisée par [HOUDAED](https://github.com/HOUDAED).

## Vue d'ensemble

```
API NASA (APOD)
      │  scripts/fetch/fetch_apod.py
      ▼
data/raw/apod_raw.json          ← données brutes
      │  scripts/clean/clean_apod.py
      ▼
data/processed/clean_apod.json  ← données nettoyées
      │  scripts/load/load_apod.py
      ▼
data/nasa.db (SQLite, table apod)
      │
      ├── analysis/queries.sql      ← analyse SQL
      └── powerbi/apod_dashboard.pbix ← dashboard
```

`main.py` enchaîne les trois étapes dans l'ordre.

## 1. Extract — `fetch_apod.py`

- Appelle `https://api.nasa.gov/planetary/apod` **année par année**, de 1995 à l'année en cours.
- 1995 commence le 16 juin (premier jour de l'APOD), la dernière année s'arrête à la date du jour.
- Pause de 0,5 seconde entre deux appels pour ne pas surcharger l'API.
- Sauvegarde tout dans `data/raw/apod_raw.json`.

## 2. Transform — `clean_apod.py`

- Garde seulement les colonnes utiles : `date`, `title`, `media_type`, `url`, `copyright`.
- Si `url` est vide, utilise `hdurl`.
- Si `copyright` est vide, met `nasa` (une publication sans crédit vient de la NASA).
- Sauvegarde dans `data/processed/clean_apod.json`.

## 3. Load — `load_apod.py`

- Crée la table `apod` si elle n'existe pas.
- Insère chaque ligne du JSON nettoyé.
- Attention : relancer le chargement réinsère toutes les lignes (doublons). Voir [Limites et prochaines étapes](Limites-et-prochaines-etapes).

## Configuration

`config/config.py` centralise les paramètres : clé API (lue dans `.env`), années de début et de fin, URL de l'API, chemin de la base.

## Autres sources NASA

La branche `dev` contient aussi des pipelines pour **NeoWs** (astéroïdes géocroiseurs), **DONKI** (météo spatiale) et **Mars Rover Photos**. Ils ne sont pas encore utilisés dans l'analyse.
