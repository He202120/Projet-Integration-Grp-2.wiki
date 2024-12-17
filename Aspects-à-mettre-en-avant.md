Points à valoriser dans le projet : originalité, complexité, fierté de l'équipe.  
  
### Intégration de python dans un projet contenant du back et du front.  
  
### Intégration de composant électronique dans un projet :   
"Un aspect central de mon projet est l'intégration de composants électroniques pour capturer des données du monde réel. J'ai utilisé un Raspberry Pi comme unité centrale pour interagir avec différents capteurs. Par exemple, la caméra connectée au Raspberry Pi est utilisée pour capturer des images de plaques d'immatriculation.

L'avantage de cette intégration est que le Raspberry Pi permet d'exécuter le traitement d'image localement tout en servant de passerelle pour communiquer avec le serveur backend. Par exemple :

La caméra détecte lorsqu'une voiture passe devant elle,
Une image est capturée et traitée en temps réel,
Ensuite, les résultats sont envoyés à l'API via une connexion réseau.
Cette interaction entre l'électronique et le logiciel démontre la synergie entre le hardware (caméra, capteurs) et le software (traitement Python et intégration API). Cela rend le projet fonctionnel et adapté à des besoins pratiques, comme la gestion d'un parking intelligent."
  
### Intégration de traitement d'image avec un OCR et OpenCV :   
"Le traitement d'image est un autre point clé de mon projet. J'ai utilisé OpenCV pour le traitement et l'amélioration des images, tandis que l'outil EasyOCR a été intégré pour la reconnaissance optique des caractères (OCR). Voici les étapes principales que j'ai réalisées :

Capture et prétraitement de l'image :
Une image est capturée par la caméra, puis traitée avec OpenCV pour améliorer sa qualité. Cela inclut la conversion en niveaux de gris, l'application de filtres pour réduire le bruit, et l'accentuation des contours pour mieux isoler la plaque d'immatriculation.

Détection de la zone de la plaque :
Avec les algorithmes de détection de contours d'OpenCV, je suis capable d'identifier les régions de l'image qui ressemblent à une plaque d'immatriculation, en me basant sur leurs dimensions et leurs caractéristiques.

Reconnaissance OCR :
Une fois la zone de la plaque isolée, j'utilise EasyOCR pour extraire le texte présent sur la plaque. Le résultat est ensuite nettoyé pour supprimer les caractères indésirables et réorganisé au format souhaité (par exemple, ajout manuel de tirets).

Vérification des données :
Le texte extrait est envoyé au backend où il est comparé à une base de données. Si une correspondance est trouvée, une action est déclenchée, comme ouvrir une barrière ou envoyer une confirmation à l'utilisateur.

  
