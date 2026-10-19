# Limites et prochaines étapes

## Limites de l'analyse

- **Recherche par mot-clé dans le titre.** Une mission citée sous un autre nom, ou seulement dans l'explication, peut passer inaperçue.
- **Point de vue de la NASA.** L'APOD montre ce que la NASA choisit de publier. Les missions chinoises, russes ou privées sont peu ou pas représentées.
- **Pas de données d'audience.** On analyse ce qui est publié, pas ce qui est vu.
- **2026 est incomplète.** Les données s'arrêtent au 4 avril 2026.

## Limites techniques

- Relancer `load_apod.py` réinsère toutes les lignes, ce qui crée des doublons.
- `copyright` n'est pas harmonisé (`nasa` / `NASA`).
- Certains titres contiennent encore « Credit: » après un retour à la ligne.

## Prochaines étapes

- [ ] Harmoniser `copyright` et nettoyer les titres dans `clean_apod.py`
- [ ] Éviter les doublons au chargement (vider la table avant, ou contrainte d'unicité sur `date`)
- [ ] Refaire la colonne `mission` en SQL avec `CASE WHEN`
- [ ] Chercher les missions aussi dans le texte d'explication
- [ ] Croiser avec les autres sources de la branche `dev` : NeoWs, DONKI, Mars Rover
