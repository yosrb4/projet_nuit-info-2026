# Musée des Époques : le musée des réussites de l'Humanité

Projet pour la **Nuit de l'Info 2026** (20e édition). Un musée virtuel accessible des inventions et innovations de 2006 à 2046.
Le visiteur remonte le temps grâce à une roue, visite six époques, rapporte six objets et reconstitue sa mémoire pour revenir en 2026.
Les fiches de sa collection s'effacent peu à peu (floues) : il les restaure en répondant à une mini-question.

## Lancement

Le site est écrit en HTML, CSS et JavaScript vanilla (modules ES). Aucun framework.

- **Développement** : `npm install` puis `npm run dev`, puis ouvrir l'adresse affichée.
- **Version à présenter** : `npm run build` produit **un seul fichier autonome `dist/index.html`** (JavaScript, CSS, globe, texture de la Terre et polices sont intégrés). Il s'ouvre par double-clic, sans réseau.
- **Hébergement statique** (GitHub Pages, Netlify) : déposer le contenu de `dist/` (un seul fichier). Netlify : dossier de publication `dist`, commande `npm run build`. GitHub Pages : publier `dist/` (par exemple avec une action ou la branche `gh-pages`).

> Remarque : la bibliothèque `globe.gl` (et `three`) est installée avec npm, puis intégrée au fichier final par la compilation. Il n'y a donc **aucun appel à un CDN** pendant la démo. La texture de la Terre est dans `assets/earth-day.jpg`, la police dans `assets/fonts/`. Le dossier `/vendor` n'est pas utilisé : le dossier `node_modules` joue ce rôle au moment de la compilation.

## Structure du code

```
index.html            Page unique (écrans, réglages, régions aria-live)
css/style.css         Thèmes sombre / clair, contraste élevé, tailles, animations
data/epoques.json     TOUTES les données : textes, palettes, défis, objets, quiz, configuration
assets/               Texture de la Terre, polices Atkinson Hyperlegible (auto-hébergées)
js/main.js            Navigation entre écrans, hall, modales (borne, personnage, défi, récompense)
js/state.js           Données, progression, tirage de la roue, niveau d'oubli, localStorage protégé
js/a11y.js            Réglages mémorisés, annonces, modales accessibles, voix (fr-FR), sons Web Audio
js/globe.js           Globe 3D (chargé à la demande) et repli propre
js/wheel.js           Roue SVG : tirage avant l'animation, calcul d'angle exact
js/scene.js           Scène : parallaxe 3 plans, marche (clavier, clic, boutons tactiles), points d'intérêt
js/decors.js          Décors, personnages et marqueurs dessinés en SVG par code
js/games.js           Les 4 mécaniques de défi (+ ordre_final) et leur registre
js/collection.js      Ma collection (souvenirs qui s'effacent) et écran de fin
js/dom.js             Utilitaires : création d'éléments, typographie française, mélange
```


