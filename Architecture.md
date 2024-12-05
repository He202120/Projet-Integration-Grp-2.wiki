## Explication de la construction du projet

# Projet

## Description textuelle :   
Ce projet vise à développer une plateforme de gestion intelligente de parkings urbains. Le système permettra aux utilisateurs de trouver et de réserver des places de parking en temps réel via une application web ou mobile. L'objectif est d'optimiser l'occupation des parkings tout en offrant des services annexes comme le paiement dématérialisé, des informations sur les véhicules électriques (stations de recharge).

Le système sera également capable d'intégrer des capteurs IoT pour surveiller l'occupation des places en temps réel et générer des statistiques sur la gestion du flux de véhicules. De plus, des outils de détection de plaque sera intégrer pour la gestion des voitures entrantes et sortantes.

## Maquette ou schéma : 
Voici la maquette de notre projet, qui consiste à une communication entre le capteur vers le rasberry pico, qui lui même envoie la détection à notre server. Le server va alors prendre une photo à l'aide de la caméra et va vérifier si la plaque est déjà enregistrée dans la base de donnèes, si oui la porte s'ouvre,si non elle reste fermée.
![image](https://github.com/user-attachments/assets/8ca213c2-5005-407a-8bf0-a7a80f42ef89)  

Pour le site, voici un petit visuel de nos premières pensée pour le front-end pour la partie administrateur:  
![image](https://github.com/user-attachments/assets/e2d043bf-9673-4ae4-b106-eb365975bd68)  

Voici une autre fonctionnalité pour notre page utilisateur, permettant de rechercher un parking en fonction du lieu où l'on se trouve.
![image](https://github.com/user-attachments/assets/9b57a042-a7a2-43b5-af58-2b7e70ede274)

## Objectif et valeur ajoutée : 
Le but de ParkSmart est d'automatiser la gestion des accès aux parkings grâce à la reconnaissance automatique des plaques d'immatriculation (ALPR). Le système simplifie les entrées et sorties des véhicules en éliminant l'utilisation de badges ou de tickets. De plus, un système d'abonnement permet aux utilisateurs réguliers de s'abonner pour un accès illimité, tout en assurant des revenus récurrents pour les gestionnaires.

L'interface est conçue pour être simple à utiliser, offrant une vue en temps réel des véhicules autorisés, et des rapports détaillés pour suivre les activités dans le parking.

## Comparaison marché : 

## Liste de contrainte : 



### A. Schémas de fonctionnement
- Schémas réseaux, électronique, base de données (DB), UML, etc.

### B. Structure de l'application
- Description détaillée de l'organisation de l'application.

### C. Conception de la base de données (DB)
- Explication de la manière dont la base de données est conçue.

### D. Présentation de l'API
- Documentation de l'API (s'il y en a), avec un lien vers la documentation.

### E. Fonctionnalités intéressantes
- Description des fonctionnalités spécifiques et du fonctionnement interne du projet.

### F. Configurations du projet
- Fichiers de configuration à inclure dans le dépôt Git (en évitant les données sensibles).

### G. Documents utiles
- Références à toute documentation nécessaire pour une compréhension approfondie du projet.
