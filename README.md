# Codecontenu — Portfolio

Portfolio professionnel de Codecontenu, développeur web indépendant basé au Tchad.

## Présentation

Ce site présente les services, les projets, les compétences et les moyens de contact de Codecontenu. Il est conçu comme une page web responsive, accessible et légère, avec une identité visuelle ivoire, argent et or.

## Fonctionnalités

- Présentation et photo de profil dans la section Accueil
- Présentation des services : site vitrine, boutique en ligne et application web
- Demande de devis via WhatsApp
- Galerie de projets avec accents dorés et détails décoratifs inspirés du diamant
- Mode clair / sombre avec mémorisation du choix
- Animations d'apparition au défilement et fond animé léger
- Formulaire de contact ouvrant le logiciel de messagerie par e-mail
- Copie rapide de l'adresse e-mail et du numéro de téléphone
- Liens vers les réseaux sociaux
- Mise en page adaptée aux mobiles, tablettes et ordinateurs
- Métadonnées SEO et améliorations d'accessibilité

## Technologies

- HTML5
- CSS3
- JavaScript natif
- Canvas 2D pour les animations d'arrière-plan

Aucun framework ni dépendance externe n'est nécessaire.

## Lancer le site en local

1. Cloner le dépôt :
   `git clone https://github.com/asraaznarulrich-glitch/Codecontenu1.git`
2. Ouvrir le dossier du projet.
3. Ouvrir `index.html` dans un navigateur.

Pour afficher la photo de profil, placer le fichier image à l'emplacement `assets/photo-profil.jpg`.

## Contact

- E-mail : [Codecontenuplus@gmail.com](mailto:Codecontenuplus@gmail.com)
- Téléphone / WhatsApp : [+235 60517623](https://wa.me/23560517623)
- GitHub : [asraaznarulrich-glitch](https://github.com/asraaznarulrich-glitch)
- YouTube : [@codecontenu2](https://youtube.com/@codecontenu2)

---

© Codecontenu — Tous droits réservés.

## Assistant IA Codecontenu

Le portfolio inclut un widget de discussion connecté à Gemini via un Cloudflare Worker. La clé Gemini reste stockée comme secret du Worker et n'est jamais incluse dans les fichiers publics du site.

### Configuration requise

Créer ces trois **Actions secrets** dans les paramètres du dépôt GitHub (`Settings → Secrets and variables → Actions`) :

- `GEMINI_API_KEY` : clé API créée dans Google AI Studio.
- `CLOUDFLARE_API_TOKEN` : jeton Cloudflare autorisé à déployer des Workers et à gérer leurs secrets.
- `CLOUDFLARE_ACCOUNT_ID` : identifiant du compte Cloudflare.

Après l'ajout des trois secrets, lancer le workflow **Deploy Codecontenu AI Worker** dans l'onglet Actions (ou pousser une modification dans `worker/`). Le workflow déploie le Worker `codecontenu-ai`, puis y ajoute la clé Gemini comme secret.

Une fois le déploiement terminé, récupérer l'URL `https://codecontenu-ai.<sous-domaine>.workers.dev` affichée par Cloudflare et remplacer la valeur de `CODECONTENU_AI_ENDPOINT` dans le script de `index.html` (remplacer `YOUR_SUBDOMAIN` par le vrai sous-domaine). Le site GitHub Pages devra ensuite être redéployé.

Le Worker autorise actuellement l'origine GitHub Pages par défaut : `https://asraaznarulrich-glitch.github.io`. Si le site utilise un domaine personnalisé ou un autre propriétaire GitHub, adapter `allowedOrigin` dans `worker/src/index.js`.

**Sécurité :** ne jamais mettre la clé Gemini dans `index.html`, un fichier JavaScript public, ni dans un commit. Définir également des limites d'utilisation/quota dans Google AI Studio et une règle de limitation de débit Cloudflare avant une ouverture publique importante.
