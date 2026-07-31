# Pagestatique — Fastfood

Page web statique réalisée par **Morel GUELLY** dans le cadre d'un exercice HTML/CSS.

## Présentation

La page met en scène le site vitrine d'un fast-food ("The fastfood") : un en-tête avec une image et un menu de navigation, une section "À propos", une section "Mission", et un formulaire de contact (pseudo, e-mail, téléphone). Le pied de page affiche un copyright.

## Stack technique

- **HTML5** : structure sémantique (`header`, `nav`, `section`, `article`, `footer`)
- **CSS3** : mise en page avec `flexbox` pour la navigation, media queries et propriétés de base (bordures, alignement, box model)
- Aucune dépendance JavaScript ni framework — page 100 % statique

## Fichiers

- `index.html` — structure de la page
- `style.css` — feuille de style
- `img1.jpg` — image d'illustration de l'en-tête

## Voir la page en local

Aucune installation n'est requise. Deux options :

1. **Ouvrir directement le fichier** : double-cliquer sur `index.html`, ou l'ouvrir depuis un navigateur (`file:///.../index.html`).
2. **Via un petit serveur local** (recommandé pour éviter les soucis de chemins relatifs) :

   ```bash
   npx serve .
   # ou
   python -m http.server 8000
   ```

   puis ouvrir `http://localhost:8000` dans un navigateur.
