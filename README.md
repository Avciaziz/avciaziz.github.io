# Maghreb Hub

Page de présentation des idées de projets. Un seul fichier, quatre langues.

## Les fichiers

- `index.html` : tout le site (texte, style, traductions). Rien à installer, rien à compiler.
- `README.md` : ce mode d'emploi.

## Mettre le site en ligne avec GitHub Pages

1. Créer un compte sur github.com, puis un dépôt **public** nommé `maghreb-hub`.
2. Dans le dépôt : **Add file > Upload files**, glisser `index.html`, puis **Commit changes**.
3. **Settings > Pages**. Dans *Source*, choisir **Deploy from a branch**, branche **main**, dossier **/(root)**, puis **Save**.
4. Attendre une à deux minutes. L'adresse est `https://VOTRE-PSEUDO.github.io/maghreb-hub/`.

À chaque modification de `index.html`, la page se met à jour toute seule après une minute environ.

## Les quatre langues

Le sélecteur en haut de page propose : Français, العربية (arabe standard), الدارجة (darija), English.
Le choix est mémorisé dans le navigateur. On peut aussi partager un lien direct :

- `?lang=fr` français
- `?lang=ar` arabe
- `?lang=ary` darija
- `?lang=en` anglais

Sans lien particulier, la page s'ouvre en français, sauf si le navigateur est réglé en arabe ou en anglais.

## Modifier un texte

Ouvrir `index.html` avec un éditeur de texte simple. Tout en bas, dans la balise `<script>`, se trouve l'objet `I18N` : un bloc par langue (`fr`, `ar`, `ary`, `en`), avec les mêmes clés. Modifier le texte entre les guillemets, puis enregistrer.

Les noms des projets (Hikaya, Zellige Studio, etc.) sont les mêmes dans les quatre langues.

## Ce que la page contient

Les projets de la note de travail, groupés en deux familles, puis les trois portails officiels. Aucune donnée n'est collectée : pas de cookie de mesure, pas de statistiques, pas de formulaire.
