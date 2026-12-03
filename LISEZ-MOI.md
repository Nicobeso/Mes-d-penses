# Mes dépenses (PWA)

## Mettre en ligne sur GitHub Pages
1. Crée un dépôt GitHub (public), par ex. `mes-depenses`.
2. Envoie-y **le contenu** du zip (index.html, manifest.json, sw.js, dossier icons, .nojekyll) à la racine du dépôt.
3. Settings > Pages > Source : *Deploy from a branch* > branche `main`, dossier `/ (root)` > Save.
4. Attends ~1 minute : l'adresse est `https://TON-PSEUDO.github.io/mes-depenses/`.

## Installer sur Android
Ouvre l'adresse dans Chrome > menu ⋮ > *Installer l'application* (ou *Ajouter à l'écran d'accueil*).

## Mettre à jour plus tard
Remplace `index.html`, change `CACHE = 'depenses-v5'` dans `sw.js` (v6, v7…) et la ligne `APP_VERSION` dans `index.html`.
Ferme puis rouvre l'application. Réglages > Données > Version affiche la version active.
Tes dépenses restent sur ton téléphone (localStorage) : fais un export JSON régulièrement.
