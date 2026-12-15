# Drone Weather — prototype PWA

## Contenu
- `index.html` : interface et logique de l'application.
- `manifest.webmanifest` : installation sur l'écran d'accueil.
- `sw.js` : cache de l'interface hors-ligne.
- `icon.svg` : icône.

## Essai local
Le GPS et les appels API du navigateur nécessitent HTTPS (ou localhost). Ouvrir directement `index.html` par double-clic ne permet donc pas un test complet.

## Mise en ligne simple
1. Créer un dépôt GitHub public nommé `drone-weather`.
2. Déposer les quatre fichiers à la racine.
3. Dans Settings > Pages, choisir Deploy from a branch, branche `main`, dossier `/root`.
4. Attendre la publication HTTPS.
5. Ouvrir l'URL publiée sur le Samsung A42 5G avec Chrome, autoriser la localisation, puis menu ⋮ > Installer l'application / Ajouter à l'écran d'accueil.

## Limites importantes du prototype
- Le vent utilise les niveaux de vent du modèle Open-Meteo disponibles jusqu'à 120 m et interpole entre les niveaux. Au-delà, la valeur est extrapolée et doit être considérée avec prudence.
- Les rafales fournies par ce flux sont à 10 m, pas à la hauteur sélectionnée.
- Température, point de rosée, humidité, couverture nuageuse, visibilité et probabilité orageuse sont des champs de modèle près du sol, pas des observations à la hauteur AGL choisie.
- La conversion hauteur AGL vers altitude au-dessus du niveau de la mer dépend du relief local. Ce prototype ne prétend pas effectuer cette correction verticale.
- L'indice givrage est un proxy très simplifié basé sur température, humidité et nuages. Il ne prédit pas l'eau surfondue ni l'accumulation de glace.
- Le nombre réel de satellites GNSS visibles n'est pas exposé par l'API de géolocalisation standard des navigateurs mobiles : la case indique ND.
- Kp est un indice géomagnétique global, pas une mesure locale de qualité GNSS.
- Les seuils par défaut configurés sont vent 50 km/h et rafales 60 km/h. Les autres paramètres doivent être réglés par l'utilisateur avant d'entrer dans la synthèse.
- La synthèse générale est un indicateur de conformité aux seuils configurés, pas une autorisation de vol. Elle ne remplace pas les limites constructeur, l'évaluation locale, les règles aéronautiques ni les procédures opérationnelles.
- Les seuils et la hauteur sont stockés localement dans le navigateur/appareil.
- Actualisation toutes les 15 minutes seulement lorsque la page est active. Pas de notification en arrière-plan.
