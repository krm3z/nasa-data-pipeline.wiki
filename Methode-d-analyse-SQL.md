# Méthode d'analyse SQL

Toutes les requêtes, avec leur interprétation en commentaire, sont dans [`analysis/queries.sql`](https://github.com/krm3z/nasa-data-pipeline/blob/main/analysis/queries.sql).

## Étape 0 : vérifier que la source est fiable

Avant d'analyser les titres, on s'assure qu'on peut comparer les années entre elles.

```sql
-- nombre total de publications
select count(*) from apod;

-- répartition images / vidéos
select media_type, count(*) from apod group by media_type;

-- nombre de publications par année
select substr(date, 1, 4), count(*) from apod group by substr(date, 1, 4);
```

Résultat : 365 ou 366 publications par an depuis 1996. Si une mission apparaît plus une année, ce n'est donc pas parce qu'il y a eu plus de publications.

## La démarche, mission par mission

On applique toujours la même méthode, du plus large au plus précis. Exemple avec Pluton :

**1. Compter par année** pour repérer les années qui ressortent

```sql
select substr(date, 1, 4), count(*)
from apod
where title like '%Pluto%'
group by substr(date, 1, 4);
```

**2. Zoomer par mois** sur l'année du pic

```sql
select substr(date, 1, 7), count(*)
from apod
where title like '%Pluto%' and date like '2015%'
group by substr(date, 1, 7);
```

**3. Lister les titres et les images** pour comprendre de quoi ils parlent

```sql
select date, title, url
from apod
where title like '%Pluto%' and substr(date, 1, 4) = '2015';
```

**4. Vérifier l'événement réel** dans des sources extérieures (date de lancement, de survol, d'atterrissage).

**5. Noter la conclusion** en commentaire dans `queries.sql`.

## Missions étudiées

| Mot-clé recherché | Pic principal | Explication |
|---|---|---|
| `Hubble` | 2009 et 2020 (12 titres) | dernière réparation (mai 2009), 30 ans (avril 2020) |
| `Webb` ou `JWST` | 2022 puis 2025 | premières images, puis usage régulier |
| `Pluto` | 2015 (20 titres) | survol par New Horizons |
| `Spirit` | 2004 | atterrissage sur Mars |
| `Curiosity`, `Perseverance` | — | suivi des rovers martiens |
| `Shuttle`, `Atlantis` | 2010–2011 | dernières missions de la navette |

## Ce que la méthode nous a appris

- **Un trou dans les données est une information.** Juillet 2011 avait 0 titre « Shuttle » alors que c'est le mois du dernier vol. En listant les titres, on a vu qu'ils disaient « Atlantis ».
- **Une mission a parfois plusieurs noms.** Webb s'écrit aussi « JWST ».
- **Un mot peut avoir deux sens.** « Endeavour » est une navette, mais aussi un cratère sur Mars.

## Fonctions SQL utilisées

`SELECT`, `COUNT`, `WHERE`, `LIKE`, `AND` / `OR`, `IN`, `GROUP BY`, `ORDER BY`, `substr`.
