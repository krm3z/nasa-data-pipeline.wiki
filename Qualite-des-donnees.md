# Qualité des données et problèmes rencontrés

Cette page liste les problèmes trouvés pendant l'analyse, comment on les a repérés et ce qu'on a fait.

| Problème | Comment on l'a repéré | Solution |
|---|---|---|
| Power BI affichait 63 millions de publications au lieu de 11 246 | le total ne correspondait pas au SQL | Power BI **additionnait** les `id`. On a passé `id` en « Ne pas résumer » |
| Juillet 2011 : 0 titre « Shuttle » le mois du dernier vol | trou inattendu en zoomant par mois | les titres disent « Atlantis » : ajout du mot-clé |
| Webb est aussi appelé « JWST » | même logique qu'Atlantis | recherche sur `Webb` **ou** `JWST` |
| « Endeavour Crater on Mars » ressortait avec les navettes | lecture des titres listés | un même mot peut désigner deux choses : vérifier les titres à la main |
| `copyright` contient `nasa` et `NASA` | `!= 'NASA'` renvoyait presque toute la table | les deux valeurs sont prises en compte dans Power BI ; correction prévue dans le nettoyage |
| 184 titres contiennent un retour à la ligne suivi de « Credit: » | aperçu dans Power Query | à corriger dans le script de nettoyage |

## Les réflexes qu'on en retient

- **Toujours comparer avec un chiffre connu.** On sait qu'il y a 11 246 lignes : un total différent signale une erreur.
- **Un résultat bizarre, on le vérifie avant de l'interpréter.** Le zéro de juillet 2011 n'était pas une absence de mission, mais un problème de mot-clé.
- **Lire les lignes, pas seulement les compteurs.** C'est en listant les titres qu'on a trouvé Atlantis et Endeavour.
