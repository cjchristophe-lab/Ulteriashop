# ULTERIA — FIRST STEP
Prototype de lancement HTML/CSS/JS, sans serveur JavaScript ni installation.

## Tester
Ouvrir index.html ou lancer `python -m http.server 8000` dans ce dossier.

## Configuration
- Date : 20 juin 2027, 19 h à Paris (17 h UTC).
- La date se configure dans `config.launchAt` en bas de index.html.
- `config.checkoutUrl` est volontairement vide. À renseigner avec une véritable URL de boutique après configuration du paiement. Aucune commande, collecte d'adresses e-mail ni transaction n'est simulée.
- Le film ULTERIA est optimisé en 720 × 1280, format 9:16, avec sa bande-son originale et les voix d’archives. La vidéo entière est visible sans recadrage en mode portrait et paysage. Le fond sombre et flouté remplit les marges lorsque l’écran n’a pas le ratio 9:16. Le bouton Voir le film permet de visionner la vidéo entière sans le compte à rebours. Le site tente une lecture sonore ; les navigateurs qui la bloquent démarrent en mode muet, et le bouton Activer le son permet de déclencher l’audio. Le film peut être mis en pause.
- Premier drop : 50 pièces, un tee-shirt oversized unisexe gris foncé. Visuel lunaire de campagne, pas un rendu du produit final.

## Déploiement
Importer les fichiers du dossier (index.html et assets/) dans un dépôt GitHub pour versionner le code. Pour le lancement commercial, connecter ce dépôt à un hébergeur autorisant le commerce en ligne. GitHub Pages n'autorise pas son utilisation comme hébergement gratuit pour une boutique ou un site principalement destiné aux transactions commerciales : https://docs.github.com/fr/pages/getting-started-with-github-pages/github-pages-limits

Avant mise en production : vérifier les droits de diffusion commerciale de toutes les archives, configurer le paiement, les stocks, prix, livraison, conditions de vente et mentions légales. Ne pas publier la musique Nomad ni diffuser le film publiquement ou commercialement sans les autorisations nécessaires. Cette archive est destinée à la prévisualisation privée.
