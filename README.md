# Le bon zinc

Trouver un bar à Bordeaux selon son envie : entre potes, romantique, voir un match, jouer, quiz, concert, vue, karaoké.

Site statique : `index.html` (bars et code), `carte/` (fond de carte), `evenements.json` (événements spéciaux).

## Ajouter un événement

Ajouter une ligne dans `evenements.json` :

```json
{"bar": "pulp", "tag": "", "title": "Soirée funk", "kind": "Concert", "date": "2027-02-12", "time": "21:00", "note": ""}
```

- `bar` : nom du bar en minuscules, sans accents, espaces ni ponctuation (« The Cock and Bull » donne `thecockandbull`).
- Pour tous les bars à matchs : `"bar": ""` et `"tag": "match"`.
- Les événements passés ne s'affichent plus.

## Sources

- Fond de carte et adresses : IGN Géoplateforme, Base Adresse Nationale.
- Une grande partie des bars : © les contributeurs d'OpenStreetMap, [licence ODbL](https://opendatacommons.org/licenses/odbl/).
- Horaires et soirées : guides et sites publics, à vérifier avant de se déplacer.

L'abus d'alcool est dangereux pour la santé, à consommer avec modération.
