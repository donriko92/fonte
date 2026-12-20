# Fonte

Carnet de musculation en français, utilisable hors-ligne sur iPhone (PWA).

**Adresse :** https://donriko92.github.io/fonte/

## Installer sur iPhone
1. Ouvrir l'adresse dans **Safari**.
2. Bouton **Partager** → **Sur l'écran d'accueil** → **Ajouter**.
3. Ouvrir Fonte depuis l'icône (les données de l'icône et celles de l'onglet Safari sont séparées).

## Données
Tout est stocké sur le téléphone (localStorage). Profil → Données → **Sauvegarder** exporte un fichier JSON, **Importer** / **Coller** le recharge.

## Publier une mise à jour
1. Modifier `index.html`.
2. Changer la version dans **les deux** fichiers : `VER` dans `index.html` et `VERSION` dans `sw.js` (même valeur, ex. `2026.12.21-1`).
3. Fusionner sur `main` : GitHub Pages republie en 1 à 2 minutes, et l'app affiche « Nouvelle version disponible ».

## Fichiers
- `index.html` : toute l'app (JS vanilla, un seul fichier)
- `sw.js` : service worker (cache hors-ligne, mises à jour)
- `manifest.webmanifest`, `icons/` : installation sur l'écran d'accueil
- `fonts/` : police Archivo embarquée pour le hors-ligne
