# NavigationEktor-graphs

Packs de graphes routables (`.neg`) pour l'application **NavigationEktor**
(navigation tout-terrain hors ligne).

## Contenu

| Fichier | Zone | Nœuds | Arcs | Taille |
|---|---|---|---|---|
| `Hauts-de-France.neg` | Nord (Douai–Cambrai–Valenciennes) | 242 701 | 583 534 | 9,9 Mo |
| `hdf.neg` | Hauts-de-France complet | 2 237 075 | 5 251 678 | 87,8 Mo |

Format binaire par tuiles (0,25°) à chargement à la demande — voir
`PLAN_ROUTAGE.md` dans le dépôt de l'app.

## Téléchargement par l'app

L'app charge `<zone>.neg` depuis `releases/latest/download/` au moment du
téléchargement de la zone de carte (modèle Guru Maps). Publier une nouvelle
release met les packs à jour sans modifier l'app.

## Données sources et licence

Ces graphes sont dérivés de données **OpenStreetMap** (© les contributeurs
OpenStreetMap), utilisées sous licence **ODbL 1.0** :
https://www.openstreetmap.org/copyright

La redistribution de ces dérivés est soumise à la même licence (partage à
l'identique) et impose l'attribution ci-dessus.
