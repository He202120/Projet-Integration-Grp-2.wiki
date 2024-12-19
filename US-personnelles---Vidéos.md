
### Indiquer la "US personnelle" de chaque étudiant :
- Lien vers le backlog
- Liens vers les vidéos de démo de la US perso

**Pour chaque vidéo :**
1. Démo de la US dans le projet
2. US bien décrite dans le backlog
3. Tâches de la US dans le gestionnaire de tâches
4. Commits liés à la US dans le gestionnaire de code
5. Explication technique détaillée du fonctionnement de la US
6. Tests mis en place pour la US

## Florian Scalais:
### US perso  
Mon US perso est la détection de plaque d'immatriculation à partir de la caméra qui est un script python utilisant easyOCR pour la détection de caractère depuis une image et openCV utilisé pour la détection de la plaque d'immatriculation depuis l'image. Lorsque la voiture passe sur l'électro-aimant, un signal est envoyé depuis le rasberry vers le script qui lance le script python. Le script va vérifier grâce à une route API si la plaque détecté est enregistrée dans la base de donnée, si oui alors le script envoie au rasberry d'ouvrir la porte pour laisser passer la voiture. L'API envoie en même temps des données à la DB tels que la date d'arrivée et l'id du parking. Par manque de matériel la logique de sortie d'une voiture a été adaptée en conséquence : si une plaque de voiture qui est détecté est déjà dans un parking alors cela veut dire qu'elle sort donc la voiture perd sa date d'arrivée et perd son id de parking et ajoute une date de sortie.  
-[Lien vers le backlog](https://github.com/He202120/Projet-Integration-Grp-2/issues/14#issuecomment-2537364091)  
-[Lien vers la vidéo démo de l'US]

## Jérôme Verkyndt
### US28 Tableau de Bord des activités des Parkings (US perso):

Voilà mon US perso, c'est la page de monitoring des parkings qui permet à l'administrateur de voir les voitures présentes dans chaque parking en temps réel pour voir le niveau de fréquentation et aussi pouvoir voir la liste des voitures présentes et trier cette liste pour mieux s'y retrouver.

![usPerso](https://github.com/user-attachments/assets/3906e6f1-be7a-47b8-ace5-4557fc3f2697)

Voici le lien de mon US dans les backlogs. Vous pouvez y retrouver sa description ainsi que tous les commits liés à cette US:
- [Lien vers le backlog](https://github.com/He202120/Projet-Integration-Grp-2/issues/28#issue-2640313837)

Voici le lien vers ma vidéo de présentation:

- [Lien vers la vidéo démo de l'US](https://ephec-my.sharepoint.com/:v:/g/personal/he202114_students_ephec_be/EZ--BZytC4lGo_XtDhyVQWsB1f8aIxhcWgHBqXBgNbi6cw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=FcfYto)

Voici pour les tests units de l'US:

- [Lien backlog des test unit de l'us ](https://github.com/He202120/Projet-Integration-Grp-2/issues/47)

- [vidéo Tests](https://ephec-my.sharepoint.com/:v:/g/personal/he202114_students_ephec_be/EXKbVkkyTe5Mhr4OlHyUg2YB78P5O8J5iCcq2azDRAnCTQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=GlK30j)

![test validation](https://github.com/user-attachments/assets/0efd8eea-e5bd-4f8f-a1af-eaaac3f5b9f5)


## TRAN THI Tony : 

Je me suis occupé de l’hébergement de l’application en utilisant un VPS. Pour simplifier, j’ai organisé tout le projet avec Docker, un conteneur Nginx pour le frontend (les fichiers dist sont copiés dedans), un conteneur pour le backend en local, et le tout connecté à un cluster MongoDB distant. Le frontend est servi en HTTPS sur le port 443, mais pour l'instant c'est toujours en selfsigned. J’ai aussi configuré les ports au niveau du VPS et je me suis assuré que Docker s’occupe du réseau interne entre les conteneurs. Je peux rapidement relancer, mettre à jour et maintenir l’application.

-[Lien vers le backlog](https://github.com/He202120/Projet-Integration-Grp-2/issues/46)      
-[Lien vers la vidéo de démo de l'US perso](https://youtu.be/i5R9lp9MVRc)

## Dimitri Meeus:
### Description:
l'Administrateur dois pouvoir à tout moment créer un abonnement, modifié son prix et pouvoir le supprimer sur une page administrateur dédié à cela.
l'Utilisateur dois pouvoir voire sur une page dédier, son abonnement actuel, jusqu'à quel date il est valide et pouvoir sélectionner s'il le souhaite un autre abonnement disponible à tout moment.

>Une meilleur description, plus complète se trouve dans le backlog que vous pouvez voir via le liens `US perso User` et `US perso Administrateur`

- [Liens de la vidéo US perso](https://www.youtube.com/watch?v=YKLbokqCSUg)
- [Liens des Commits](https://github.com/He202120/Projet-Integration-Grp-2/commit/a7de89cba55eefc8a89af85b1d57f617b237fefc)
### Liens du Backlog (US séparé en deux partie) :
- [US perso Administrateur](https://github.com/users/He202120/projects/4/views/1?pane=issue&itemId=91270432&issue=He202120%7CProjet-Integration-Grp-2%7C42)
- [US perso User](https://github.com/users/He202120/projects/4/views/1?pane=issue&itemId=91270104&issue=He202120%7CProjet-Integration-Grp-2%7C43)
### Commits : 
- [mise à jour model](https://github.com/He202120/Projet-Integration-Grp-2/commit/31466563cc50eeaa92be9c18b8191df078a8769a)
- [page admin et page user](https://github.com/He202120/Projet-Integration-Grp-2/commit/fc32f93a31be1eca101cd0d10b5a7482790b09d9)
- [ajout admin liste subscription](https://github.com/He202120/Projet-Integration-Grp-2/commit/4684d839c9dd7f4909013b7ae75664efe3097527#diff-62ebd7901513b1a1cfdfbf84ccbace3466481fb231cf9a70e00d73c16d7b4cc6)
- [ajout update et delete](https://github.com/He202120/Projet-Integration-Grp-2/commit/2459da0c2864700771d64d060a5569b40efa487c)
- [user update en temps réel subscription](https://github.com/He202120/Projet-Integration-Grp-2/commit/c15d2acf12908c11a873d433305d9454f9a18819)

## Wilfried Zanmo 

[Lien vers le backlog](https://github.com/users/He202120/projects/4?pane=issue&itemId=87171030&issue=He202120%7CProjet-Integration-Grp-2%7C29)  
[us_video_perso](https://youtu.be/P5MG1IThDKA)
# Epic: Gestion des commentaires des utilisateurs

## Description
Cette épique concerne les fonctionnalités permettant aux utilisateurs d'ajouter et de consulter des commentaires, ainsi que la gestion de ces avis par les administrateurs.

---

## User Stories

### US 1: Ajout de commentaire par l'utilisateur
**En tant que** utilisateur,  
**Je veux** ajouter un commentaire sur une réservation terminée ou un emplacement spécifique,  
**Afin de** partager mon expérience ou mon opinion.

#### Critères d'acceptation
- L'utilisateur peut soumettre un commentaire sur une réservation terminée ou un emplacement spécifique.
- Le commentaire doit inclure un champ de texte contenant entre 20 et 500 caractères.
- Après soumission, la page des avis est rafraîchie, et le commentaire de l'utilisateur apparaît immédiatement en dessous.

---

### US 2: Affichage des commentaires
**En tant que** utilisateur,  
**Je veux** consulter les commentaires approuvés sur un emplacement de parking,  
**Afin de** obtenir des retours d'autres utilisateurs.

#### Critères d'acceptation
- Tous les utilisateurs peuvent consulter les commentaires approuvés.
- Les commentaires sont affichés par ordre chronologique décroissant, du plus récent au plus ancien.
- Chaque commentaire affiche les informations suivantes : nom de l'utilisateur, date, texte du commentaire, et note attribuée.

---

### US 3: Modification des commentaires
**En tant que** utilisateur,  
**Je veux** que mon commentaire soit définitif une fois soumis,  
**Afin de** garantir l'authenticité des avis.

#### Critères d'acceptation
- Une fois soumis, le commentaire ne peut plus être modifié par l'utilisateur.
- L'administrateur a la possibilité de supprimer les commentaires.

---

### US 4: Gestion des commentaires par l'administrateur
**En tant que** administrateur,  
**Je veux** gérer les commentaires soumis par les utilisateurs,  
**Afin de** modérer les avis et maintenir leur pertinence.

#### Critères d'acceptation
- L'administrateur peut consulter tous les commentaires, y compris ceux en attente d'approbation.
- L'administrateur peut supprimer un commentaire.
- Une barre de recherche permet de rechercher des commentaires en fonction de leur note.
- Un graphique affiche une colonne pour chaque note (de 1 à 5), se remplissant dynamiquement en fonction des avis présents.
- La moyenne globale des avis (sur 5) est affichée.  

![image](https://github.com/user-attachments/assets/a0fe7478-3cd1-4e3f-a777-2a2d5765da47)


---

## Priorité
Cette épique est prioritaire pour améliorer l'expérience utilisateur et permettre une gestion efficace des commentaires.


## Charlier Martin

Etant donné que les US autour ne sont pas asser grosses pour faire passer une US comme US perso j'ai décidé d'en réaliser 2 pour avoir un travail assez conséquent.

### US33 -  [Code permettant de faire ouvrir la barrière](https://github.com/He202120/Projet-Integration-Grp-2/pull/33)

Vidéo présentation de l'US : [ici](https://www.youtube.com/watch?v=rzF_PX5QkYs)  
Vidéo présentation de ma seconde US : [ici](https://youtu.be/kwGSHtmNbqo)  
Vidéo présentation du testing : [ici](https://youtu.be/noO832CT--o)  

En tant qu'administrateur, je voudrais un système de détection d'un véhicule afin de savoir si un véhicule se trouve devant la barrière.

**Description:**  
L'administateur voudrait un système de détection, ici par électro-aimant, qui permet dans un premier temps, de savoir si un véhicule patiente devant la barrière. Et dans un second temps, de permettre de sécuriser notre système afin de savoir si la charge métallique est assez conséquente pour être un véhicule et non un vélo ou autre véhicule qui pourrait endommager notre détecteur.

**Critère d’acceptation:**  
Le système est fonctionnel avec n'importe quel type de véhicule motorisé, la détection se fait presque instantanément 

**Taches Techniques:**  
Détection de n'importe quel véhicule motorisé.
Reception du signal presque instantané.
Discretion du système pour éviter de le contourner.

Schéma du système:  

![image](https://github.com/user-attachments/assets/97229bf7-5ddb-4834-ada0-8e03311cd6fe)

### US7 - [Etablir la connexion entre le pico et le logiciel de traitement](https://github.com/users/He202120/projects/4/views/1?pane=issue&itemId=81174411&issue=He202120%7CProjet-Integration-Grp-2%7C7)
Vidéo de présentation de l'US : [ici](https://www.youtube.com/watch?v=JTzW5KZOk0w)

En tant que client d'un parking sécurisé,
je souhaiterais une connexion entre mon système de detection électro-magnétique et mon logiciel de traitement de la plaque afin que la porte puisse s'ouvrir a distance.

**Description:**  

L'administateur voudrait avoir un connexion distant entre son logiciel de traitement et le capteur de son portail. La mise en place de la connexion doit être asser simple pour pouvoir être appliqué à n'importe quel parking. La sécurité doit bien évidemment être appliqué pour éviter que n'importe qui ouvre le portail.

**Critères d'acceptation:**  

La connexion entre le capteur (pico) et la logiciel de traitement doit être sans latence
La connexion doit être sécurisé pour éviter que n'importe qui puisse ouvrir le portail.
La connexion doit pouvoir se faire depuis n'importe quel réseau distant pour avoir un accès sur tout les parkings depuis n'importe où.

**Taches technique:**  

La connexion entre le capteur (pico) et la logiciel de traitement.
La connexion doit être sécurisé.
La connexion doit pouvoir se faire depuis n'importe quel réseau distant.

### Maquette du projet
J'ai aussi réalisé la maquette qui servira pour notre présentation :  
![image](https://github.com/user-attachments/assets/1ada6e02-c3ed-4471-9f80-080d90d0f6a9)

## Ciamala Kombe Greg

Lien vers US Perso Projet: [DESCRIPTION US](https://github.com/users/He202120/projects/4/views/1?pane=issue&itemId=81172683&issue=He202120%7CProjet-Integration-Grp-2%7C10)

Lien vers vidéo: [US PERSO](https://ephec.sharepoint.com/sites/2024ProjetdintgrationT3042-Groupe2/_layouts/15/stream.aspx?id=%2Fsites%2F2024ProjetdintgrationT3042-Groupe2%2FDocuments%20partages%2FG2-Parking%2FVidéos%20US%20persos%2FCiamalaKombeGreg_USPERSO%2Emp4&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2Eb5f150a5-41f5-425e-86cf-4ca70774eb3d)

Commit 1: [Initialisation](https://github.com/He202120/Projet-Integration-Grp-2/commit/528f8903b11713f67d454aede0f4c1054f9c5a06)

Commit 2: [Affichage](https://github.com/He202120/Projet-Integration-Grp-2/commit/ade36df866e12c8ed33e70f570d55e1de772933c)
 
Commit 3: [Markers](https://github.com/He202120/Projet-Integration-Grp-2/commit/f73ead5cb853a7f94a3c9e659d51aeb510d8a87d)

Commit 4: [Finalisation](https://github.com/He202120/Projet-Integration-Grp-2/commit/936b65dfd60cf88333610a780f2e3c2ccb532cce)