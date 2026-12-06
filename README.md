# Darija Academy MA 🇲🇦

Application web installable (PWA) pour apprendre le darija marocain.

## Publier l'application avec GitHub Pages

1. Crée un dépôt GitHub nommé `darija-academy-ma`.
2. Envoie **tous les fichiers de ce dossier** à la racine du dépôt (ne mets pas `index.html` dans un sous-dossier).
3. Dans GitHub, ouvre **Settings → Pages**.
4. Dans **Build and deployment**, choisis **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`. Enregistre.
5. Attends la publication. Ton application sera disponible à l'adresse `https://TON-PSEUDO.github.io/darija-academy-ma/`.

## Installer sur Android avec Chrome

1. Ouvre l'adresse GitHub Pages de l'application dans Chrome.
2. Ouvre le menu ⋮ de Chrome.
3. Appuie sur **Installer l'application** ou **Ajouter à l'écran d'accueil**.
4. Confirme. L'icône Darija Academy MA apparaîtra sur ton téléphone.

## Fichiers

- `index.html` : application.
- `manifest.webmanifest` : nom, icônes et paramètres d'installation.
- `sw.js` : mise en cache pour une utilisation hors connexion après le premier chargement.
- `icon-192.png` et `icon-512.png` : icônes de l'application.
- `.nojekyll` : désactive le traitement Jekyll de GitHub Pages.

> Important : l'installation PWA nécessite une adresse HTTPS. GitHub Pages fournit HTTPS automatiquement. Après une mise à jour, recharge l'application ; si l'ancienne version reste affichée, ferme-la puis rouvre-la.
