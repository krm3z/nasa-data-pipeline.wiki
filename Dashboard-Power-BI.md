# Dashboard Power BI

Fichier : [`powerbi/apod_dashboard.pbix`](https://github.com/krm3z/nasa-data-pipeline/blob/main/powerbi/apod_dashboard.pbix) (à ouvrir avec Power BI Desktop).

## Page 1 : vérifications de la source

![Premières vérifications](https://raw.githubusercontent.com/krm3z/nasa-data-pipeline/main/docs/dashboard.png)

Cette page montre que l'APOD est une source régulière : une publication par jour, la part d'images et de vidéos, et la part de photos venant de l'extérieur de la NASA.

## Page 2 : les missions

![Missions](https://raw.githubusercontent.com/krm3z/nasa-data-pipeline/main/docs/missions.png)

Histogramme empilé : une barre par année, une couleur par mission, et des annotations sur les événements qui expliquent les pics.

## Comment il a été construit

1. **Import** : export de la table `apod` en CSV, puis chargement dans Power BI.
2. **Power Query** : création d'une colonne conditionnelle `mission`.
   - si le titre contient « Hubble » → Hubble
   - si le titre contient « Webb » ou « JWST » → Webb
   - et ainsi de suite pour chaque mission

   C'est l'équivalent d'un `CASE WHEN` en SQL.
3. **Visuel** : histogramme empilé, années en abscisse, nombre de publications en ordonnée, légende = `mission`.
4. **Filtre** : on retire les publications qui ne citent aucune mission.
5. **Annotations** : zones de texte sur les événements clés.

## Contrôle des chiffres

Chaque total Power BI a été comparé au résultat SQL équivalent. Exemple : 196 titres Hubble et 55 titres de rovers martiens, identiques dans les deux outils.
