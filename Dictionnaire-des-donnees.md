# Dictionnaire des données

## Table `apod`

Base : `data/nasa.db` (SQLite). Une ligne = une publication APOD.

| Colonne | Type | Description | Exemple |
|---|---|---|---|
| `id` | INTEGER | Identifiant technique, auto-incrémenté | `1` |
| `date` | TEXT | Date de publication, format `AAAA-MM-JJ` | `2015-07-14` |
| `title` | TEXT | Titre de la publication | `Pluto Resolved` |
| `media_type` | TEXT | `image` ou `video` | `image` |
| `url` | TEXT | Lien vers l'image ou la vidéo | `https://apod.nasa.gov/...` |
| `copyright` | TEXT | Auteur de l'image, `nasa` si aucun crédit | `nasa` |

## Points d'attention

- `date` est stockée en **texte**. Pour extraire l'année, on utilise `substr(date, 1, 4)` ; pour le mois, `substr(date, 1, 7)`.
- `id` est un identifiant, pas une mesure : il ne faut **jamais** l'additionner (voir [Qualité des données](Qualite-des-donnees)).
- `copyright` contient à la fois `nasa` et `NASA` sur quelques lignes.
- 184 titres contiennent un retour à la ligne suivi de « Credit: ».

## Chiffres de contrôle

| Indicateur | Valeur |
|---|---|
| Nombre de lignes | 11 246 |
| Première date | 1995-06-16 |
| Dernière date | 2026-04-04 |
| Images | environ 96 % |
| Vidéos | environ 3,5 % |
| Publications par an depuis 1996 | 365 ou 366 (aucun jour manqué) |
