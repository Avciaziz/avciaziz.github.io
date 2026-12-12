# MAGHREB — portail statique

Site de démonstration responsive en HTML, CSS et JavaScript, sans dépendance à un serveur applicatif.

## Contenu
- `index.html` : accueil
- `pays.html` : fiches pays
- `article.html` : modèle d'article
- `rubrique.html` : modèle de rubrique
- `outils.html` : outils pratiques
- `apropos.html`, `contact.html`, `mentions.html`
- `styles.css`, `script.js`
- `assets/favicon.svg`

## Prévisualiser
Ouvrir `index.html` dans un navigateur. Pour un aperçu local plus fiable, lancer un serveur statique depuis ce dossier, par exemple :
`python -m http.server 8000`
puis ouvrir `http://localhost:8000`.

## Hébergement gratuit — GitHub Pages
1. Créer un compte GitHub et un dépôt public, par exemple `maghreb-portal`.
2. Envoyer tous les fichiers et dossiers de cette archive à la racine du dépôt.
3. Dans le dépôt, ouvrir **Settings → Pages**.
4. Dans **Build and deployment**, choisir **Deploy from a branch**, puis `main` et `/ (root)`.
5. Enregistrer. GitHub Pages publiera le site à l'adresse fournie dans Settings → Pages.

Cloudflare Pages peut aussi héberger ce site gratuitement : importer le dépôt GitHub, choisir un déploiement statique et ne définir aucune commande de build.

## Avant la publication publique
- Remplacer les textes de démonstration par des articles vérifiés et sourcés.
- Ajouter les coordonnées de l'éditeur, l'équipe et les mentions légales adaptées.
- Vérifier les droits et licences des images. Les photos distantes de démonstration proviennent d'Unsplash et nécessitent une vérification de licence et de disponibilité pour l'usage prévu.
- Ajouter une solution réelle de newsletter et de formulaire de contact si souhaité.
- Configurer un domaine personnalisé si nécessaire (le domaine lui-même est généralement payant).
- Vérifier les contenus traduits. La version arabe de cette démo traduit les éléments principaux de l'interface, mais pas encore toutes les pages secondaires.
- Ajouter un CMS et une base de données uniquement si une publication dynamique, des comptes utilisateurs ou des annonces sont nécessaires.

## Limites de cette version gratuite
Cette version est un site statique : aucune base de données, aucun compte utilisateur, aucun back-office, aucun flux d'actualités automatique, aucun envoi réel de newsletter et aucun taux de change en direct. Les formulaires affichent un message de démonstration. Les outils locaux fonctionnent dans le navigateur.
