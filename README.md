# CAPTAIN-ImageDataEraser

Redimensionne, compresse et convertit des images en WebP, et supprime leurs métadonnées GPS. Un outil gratuit de [Captain Soluce](https://www.captainsoluce.fr).

Sur le site : https://www.captainsoluce.fr/captain-imagedataeraser

## Fichiers

- `index.html` : l’outil complet (style, structure et script).
- `integration-odoo.html` : le code à coller dans un bloc « Embed Code » d’Odoo.

## Mise à jour

À chaque chargement, la page du site lit `index.html` sur la branche `main` et l’affiche dans un cadre isolé. Une modification de ce fichier apparaît donc sur le site en quelques minutes, sans toucher à Odoo.

## Données

Les images restent dans le navigateur. Le code étant chargé depuis GitHub, GitHub reçoit l’adresse IP des visiteurs.

## Droits

Auteur : Vincent Pleux. © 2026 Vincent Pleux et CAPTAIN SOLUCE. Code sous licence [PolyForm Noncommercial 1.0.0](LICENSE) : vous pouvez l'utiliser, le modifier et le partager à des fins non commerciales, en conservant la mention « Required Notice » du fichier `LICENSE`. L'usage commercial demande un accord : voir [USAGE-COMMERCIAL.md](USAGE-COMMERCIAL.md).
