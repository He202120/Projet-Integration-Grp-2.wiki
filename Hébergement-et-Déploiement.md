## A. Hébergement de l'application

Notre application est hébergée sur un VPS, ce qui nous permet de garder la main sur l’environnement, les ressources, et la configuration réseau. Nous utilisons Docker pour empaqueter chacun des composants (frontend, backend) dans leurs propres conteneurs. Le frontend (fichiers statiques produits par npm run build) est servi par un serveur Nginx, tandis que le backend (par exemple un serveur Node.js/Express) tourne dans un autre conteneur. La base de données, elle, est fournie par un cluster MongoDB externe, ce qui simplifie la maintenance et l’évolutivité.

### Comment : ###

* Nous utilisons Docker pour conteneuriser chaque composant de l’application. Cela garantit une bonne portabilité, une uniformisation de l’environnement (même version de Node.js, Nginx, etc.), et une isolation propre entre les services.
* Le frontend est servi par un conteneur Nginx, qui délivre les fichiers statiques générés par **npm run build** (dossier **dist/**).
* Le backend (Node.js/Express) fonctionne dans un conteneur séparé et communique avec le cluster MongoDB via une URL fournie en variable d’environnement (ex. **MONGODB_URI**).
* Le trafic est initialement géré en HTTP via le port 80, avec la possibilité de configurer le HTTPS soit via un certificat auto-signé pour les tests, soit via un certificat émis par une autorité de confiance (Let’s Encrypt) une fois un nom de domaine disponible.

### Configuration :

* Pare-feu (UFW) : Le pare-feu du VPS autorise le trafic sur les ports 80 (HTTP) et 443 (HTTPS). D’autres ports ne sont ouverts qu’en cas de besoin.
* Variables d’environnement : Des variables d’environnement (ex. MONGODB_URI, API_URL) sont gérées par Docker Compose ou des fichiers **.env** pour ne pas exposer d’informations sensibles dans le code.
* Réseau Docker : Un réseau interne Docker relie le conteneur du backend à celui du frontend (si nécessaire), évitant d’exposer des ports internes inutilement.

### Mise en place :

1. Cloner le dépôt sur le VPS et faire **npm run build** pour générer les fichiers du frontend.
2. Créer les **Dockerfile** pour le frontend et le backend, ajuster **docker-compose.yml**.
3. Lancer **docker-compose up -d** pour démarrer les conteneurs. Le frontend sera accessible en HTTP via l’IP du VPS, le backend tournera en interne et communiquera avec le cluster MongoDB.

## B. Déploiement de l'application

Le déploiement sur le VPS est pensé pour être facile et rapide grâce à Docker. Lorsqu’on a de nouvelles modifications dans le code, on les récupère, on reconstruit les images Docker, puis on relance les conteneurs.

### Étapes type :

1. Se connecter en SSH au VPS et faire un git pull pour récupérer les dernières modifs.
2. Si le frontend a changé, refaire un npm run build pour actualiser les fichiers statiques.
3. Lancer docker-compose build pour reconstruire les images du frontend et/ou du backend.
4. Lancer docker-compose up -d pour redémarrer les conteneurs avec la nouvelle version du code.
5. Vérifier que tout est OK : accès au site via http://IP_VPS, tests d’API côté backend, consultation des logs (docker logs <container>).

Ce système permet de passer en production rapidement, de revenir en arrière si besoin (en relançant un ancien tag ou une ancienne branche), et de préparer le terrain pour intégrer un nom de domaine et un certificat SSL officiel par la suite. Le but est que le déploiement ne soit plus une contrainte, mais juste une simple procédure à suivre.