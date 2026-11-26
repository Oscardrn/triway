# TriWay

Le GPS du tri des déchets à l'hôpital : **1 déchet → 1 couleur → 1 chemin**.

Démo : https://oscardrn.github.io/triway/

## Fonctions

- Un QR code par poste, qui ouvre « Où je jette ? » sur le bon poste
- Navigation pas à pas jusqu'au point de tri le plus proche
- Recalcul en cas de bac plein ou de couloir bloqué
- Armoires avec ouvertures à la forme du déchet et niveau des bacs
- Aide au choix de l'emplacement d'un nouveau point de tri

Le plan, les distances et les niveaux des bacs sont des données d'exemple.

## QR codes

- Affiches à imprimer : https://oscardrn.github.io/triway/affiches.html
- Scanner un code avec l'appareil photo du téléphone ouvre l'app sur le bon poste.
- Le bouton « Scanner un QR code » de l'app lit aussi ces codes. L'image reste sur le téléphone.

La liste des postes est présente dans `index.html` et dans `affiches.html` : modifier les deux ensemble.

## Lancer en local

```
py -m http.server 8000
```

Puis ouvrir http://localhost:8000.

L'application tient dans `index.html`. La police et la librairie QR sont chargées depuis Internet.

## Publication

GitHub Pages sert la branche `main` (racine).

Pour utiliser un sous-domaine plus tard :

1. Chez le fournisseur DNS, ajouter un enregistrement `CNAME` du sous-domaine vers `oscardrn.github.io`.
2. Dans le dépôt, ouvrir Settings → Pages et saisir ce sous-domaine dans « Custom domain ».
