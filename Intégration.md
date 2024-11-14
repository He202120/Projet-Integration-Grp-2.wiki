# Intégration

## Intégration de différentes technologies

### Traitement de Signaux :
Utilisation du traitement d'image pour le flux vidéo de la caméra afin de vérifier si la plaque de la voiture fait partie de la base de données et donc autorise la voiture à passer. Donc nous utilisons un OCR (EasyOCR) qui sert à transformer le texte sur une image en texte don récupérer la plaque d'immatriculation sur une image.

### Développement Informatique :
Développement d'un site web pour la gestion des utilisateurs et l'affichage des parkings libres et occupés. Donc nous avons une partie utilisateur qui contient les différents parkings et les places que chacun contient. Il y a aussi possibilité de réservé une place et de prendre un abonnement pour usage plus régulier. Du côté administrateur, il peut voir les différentes voitures qui sont rentrées et sorties. Il a aussi la capacité pour l'administrateur d'ouvrir la porte lui même en cas de problème si la porte ne s'ouvre pas pour différentes raisons.

### Électronique :
Création d'une petite barrière électronique qui s'ouvre et se referme grâce à un servo-moteur. Elle s'ouvre lorsque la plaque est détecté et trouvé dans la DB. La caméra prend la photo lorsque le capteur électro-magnétique détecte une voiture, cette photo est traité par le programme de détection et ensuite si la plaque est dans la DB alors un signal est envoyé au rasberry qui va déclencher le servo-moteur pour ouvrir la porte. Apres un certain timer (pas encore défini) quand la voiture quitte le capteur électro-magnétique, la porte se ferme.

### Administration des systèmes et réseaux :
Déploiement sécurisé du site web sur un serveur en ligne.
