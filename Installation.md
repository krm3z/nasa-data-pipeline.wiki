# Installation et lancement

## Prérequis

- Python 3.11
- Une clé API NASA gratuite : https://api.nasa.gov
- Power BI Desktop (pour le dashboard)
- Docker (optionnel)

## Installation

```bash
git clone https://github.com/krm3z/nasa-data-pipeline.git
cd nasa-data-pipeline
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Ouvrir `.env` et remplacer `your_api_key_here` par sa clé.

> ⚠️ Le fichier `.env` ne doit **jamais** être commité. Il est déjà dans le `.gitignore`.

## Lancer le pipeline

Tout d'un coup :

```bash
python main.py
```

Étape par étape :

```bash
python -m scripts.fetch.fetch_apod
python -m scripts.clean.clean_apod
python -m scripts.load.load_apod
```

Avec Docker :

```bash
docker build -t nasa-pipeline .
docker run --env-file .env nasa-pipeline
```

## Lancer l'analyse

```bash
sqlite3 data/nasa.db < analysis/queries.sql
```

## Ouvrir le dashboard

Ouvrir `powerbi/apod_dashboard.pbix` avec Power BI Desktop.
