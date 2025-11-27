Pour les développeurs

- Pour lancer localement : servir le dossier racine (ex : `python3 -m http.server 8000`) et ouvrir `http://127.0.0.1:8000`.
- Les données de test sont dans `data.json`. Pour ajouter une annonce, suivre le schéma JSON existant.
- Favoris : stockés côté client dans `localStorage` sous la clé `favorites` (tableau d'IDs).

Bonne pratique : pour toute modification de format de `data.json`, documenter la nouvelle structure dans ce Wiki et migrer les données existantes.