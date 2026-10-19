# NASA Data Pipeline — Wiki

Bienvenue sur le wiki du projet. Le [README](https://github.com/krm3z/nasa-data-pipeline#readme) présente le projet en bref. Ici, on détaille comment il est construit, comment on a analysé les données et ce qu'on a appris en route.

## Le projet en une phrase

On collecte 30 ans de publications APOD (Astronomy Picture of the Day) via l'API de la NASA, on les stocke dans une base SQLite, puis on les analyse en SQL et dans Power BI pour répondre à une question :

> **Comment les données ouvertes de la NASA permettent-elles de retracer l'évolution de l'exploration spatiale moderne ?**

## Chiffres clés

| | |
|---|---|
| Publications analysées | 11 246 |
| Période | 16/06/1995 → 04/04/2026 |
| Missions suivies | Hubble, Webb, Pluton (New Horizons), Spirit, Curiosity, Perseverance, navette spatiale / Atlantis |
| Outils | Python, SQLite, SQL, Power BI, Docker, Git |

## Sommaire

1. [Problématique et résultats](Problematique-et-resultats)
2. [Architecture du pipeline](Architecture-du-pipeline)
3. [Dictionnaire des données](Dictionnaire-des-donnees)
4. [Méthode d'analyse SQL](Methode-d-analyse-SQL)
5. [Dashboard Power BI](Dashboard-Power-BI)
6. [Qualité des données et problèmes rencontrés](Qualite-des-donnees)
7. [Limites et prochaines étapes](Limites-et-prochaines-etapes)
8. [Installation et lancement](Installation)
9. [Organisation de l'équipe](Organisation-de-l-equipe)

## Équipe

| Membre | Rôle |
|---|---|
| [HOUDAED](https://github.com/HOUDAED) | Data engineering : pipeline ETL, Docker, autres sources NASA |
| [krm3z](https://github.com/krm3z) | Data analysis : SQL, enquêtes par mission, Power BI, documentation |

Projet réalisé en binôme dans le cadre du Bachelor IA & Data (Ynov).
