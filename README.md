# MAGHREB — Maghreb Hub

Portail documentaire statique sur les cinq pays du Maghreb (Maroc, Algérie, Tunisie, Libye, Mauritanie), en français, arabe et anglais.

Éditeur : Maghreb Hub. Dernière mise à jour générale : 12 décembre 2026.

## Pages
- `index.html` : accueil (repères, dossiers, pays, thèmes, outils)
- `pays.html` : fiches pays — `?country=maroc|algerie|tunisie|libye|mauritanie`
- `article.html` : dossiers — `?id=panorama|economie|patrimoine`
- `rubrique.html` : rubriques — `?topic=economie|culture|education|tourisme|technologie|societe|histoire|regions|actualites`
- `outils.html` : convertisseurs hors ligne et annuaire des sources officielles
- `apropos.html`, `contact.html`, `mentions.html`
- `styles.css`, `script.js` (traductions FR/AR/EN), `assets/`

## Langues
`script.js` contient l'objet `translations` (fr, ar, en) et applique les traductions aux éléments portant `data-i18n`. Le choix de langue est mémorisé dans le navigateur ; `?lang=ar` force une langue (utile pour les captures). L'arabe bascule la page en `dir="rtl"`.

## Règle éditoriale
- Aucun chiffre sans source : chaque page affiche sa date de mise à jour et un bloc « Sources » avec les liens consultés.
- Sources privilégiées : instituts statistiques nationaux, banques centrales, ministères, Banque mondiale, UNESCO.
- Quand une donnée n'est pas disponible ou comparable, la page le dit au lieu d'estimer.

## Prévisualiser
Ouvrir `index.html` dans un navigateur, ou lancer un serveur statique depuis ce dossier :
`python -m http.server 8000` puis `http://localhost:8000`.

## Publier sur GitHub Pages
1. Envoyer tous les fichiers et dossiers à la racine du dépôt (branche `main`).
2. Settings → Pages → Deploy from a branch → `main` / `(root)`.
3. Enregistrer ; l'adresse est fournie dans Settings → Pages.
