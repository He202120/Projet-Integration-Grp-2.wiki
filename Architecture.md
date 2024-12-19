# Projet

## Description textuelle :   
Ce projet vise à développer une plateforme de gestion intelligente de parkings urbains. Le système permettra aux utilisateurs de trouver et de réserver des places de parking en temps réel via une application web ou mobile. L'objectif est d'optimiser l'occupation des parkings tout en offrant des services annexes comme le paiement dématérialisé, des informations sur les véhicules électriques (stations de recharge).

Le système sera également capable d'intégrer des capteurs IoT pour surveiller l'occupation des places en temps réel et générer des statistiques sur la gestion du flux de véhicules. De plus, des outils de détection de plaque sera intégrer pour la gestion des voitures entrantes et sortantes.

## Maquette ou schéma : 
Voici la maquette de notre projet, qui consiste à une communication entre le capteur vers le rasberry pico, qui lui même envoie la détection à notre server. Le server va alors prendre une photo à l'aide de la caméra et va vérifier si la plaque est déjà enregistrée dans la base de donnèes, si oui la porte s'ouvre,si non elle reste fermée.  

![image](https://github.com/user-attachments/assets/8ca213c2-5005-407a-8bf0-a7a80f42ef89)  


Voici la structure de notre api via le fichier swagger généré :  

![image](https://github.com/user-attachments/assets/c71a368d-24a0-42dc-b3f2-d5f2f11ccfa5)  

Voici la maquette de notre schéma élèctronique pour le capteur magnétique :  

![image](https://github.com/user-attachments/assets/895b2368-6ecb-45e8-af78-0ce9b9652198)  


Pour le site, voici un petit visuel de nos premières pensée pour le front-end pour la partie administrateur:  
![image](https://github.com/user-attachments/assets/e2d043bf-9673-4ae4-b106-eb365975bd68)  

Voici une autre fonctionnalité pour notre page utilisateur, permettant de rechercher un parking en fonction du lieu où l'on se trouve.  
![image](https://github.com/user-attachments/assets/9b57a042-a7a2-43b5-af58-2b7e70ede274)

## Objectif et valeur ajoutée : 
Le but de ParkSmart est d'automatiser la gestion des accès aux parkings grâce à la reconnaissance automatique des plaques d'immatriculation (ALPR). Le système simplifie les entrées et sorties des véhicules en éliminant l'utilisation de badges ou de tickets. De plus, un système d'abonnement permet aux utilisateurs réguliers de s'abonner pour un accès illimité, tout en assurant des revenus récurrents pour les gestionnaires.

L'interface est conçue pour être simple à utiliser, offrant une vue en temps réel des véhicules autorisés, et des rapports détaillés pour suivre les activités dans le parking.

## Conception de la base de données (DB)

Voilà le schéma de notre DB en mongoDB. Elle se compose des quatre tables suivantes : User, Admins, Parkings, Subscriptions, Parkingdatas et Avis.

![dbPhoto](https://github.com/user-attachments/assets/5a8007ba-3f84-494c-861c-3913c58a50c2)


### Table des Utilisateurs

name: Le nom de l'utilisateur 
firstname: Le prénom de l'utilisateur  
email: L'email de l'utilisateur  
password: Le mot de passe de l'utilisateur  
blocked: Indique si l'utilisateur est bloqué (boolean)  
plate: La plaque d'immatriculation de la voiture de l'utilisateur  
telephone: Le numéro de téléphone de l'utilisateur  
parking_id: L'id du parking où l'utilisateur est présent (s'il y est actuellement)  
type_subscription: Le type de l'abonnement de l'utilisateur 
subscription_end_date: Date de fin de l'abonnement
arrival_time: La date et l'heure d'entrée dans le parking  
requires_accessible_parking: permet de savoir si l'utilisateur est PMR via un boolean.
createAt: La date de création du compte  
updateAt: La date de la dernière modification du compte  

### Table Parking

name: Le nom du parking  
_id: Id du parking
name: Nom du parking
contact: Le numéro de téléphone a appeler pour ce parking  
longitude: La longitude des coordonnées du parking  
latitude: La latitude des coordonnées du parking  
max_places: Le nombre maximum de places dans le parking  
reduced_mobility_spots: Permet de savoir combien de place PMR a ce Parking

### Tables des Avis 

userId: L'identifiant de l'utilisateur (nom de l'utilisateur qui a laissé l'avis)  
rating: La note attribuée, entre 0 et 5  
comment: Le commentaire (l'avis laissé par l'utilisateur)  
createdAt: La date à laquelle l'avis a été rédigé 

### Tables parking data (conserve les donné des entrées)
parking_name: Nom du parking ou a eu lieu l'entrée
date: date et heure d'entrée dans le parking
time: Temp passé dans le parking
plate: Plaque de la voiture

### Tables des abonnements (subscriptions)
_id
name: Nom de l'abonnement
time: Durée de l'abonnement
price: Prix de l'abonnement
createAt: La date de création de l'abonnement
updateAt: La date de la dernière modification de l'abonnement 

### Table des admins

name: Le nom de l'utilisateur 
email: L'email de l'admin  
password: Le mot de passe de l'admin  
createAt: La date de création du compte admin
updateAt: La date de la dernière modification du compte admin

