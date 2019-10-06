# Architecture du projet
* Partie 1: Partie graphique, grâce aux interactions utilisateurs nous allons acquérir des données
* Partie 2: Traitement et apprentissage avec les données acquises
* Partie 3: Restitution des informations, indiqué à l'utilisateur s'il a trop bu ou non
(Possibilité de présenter un graphique de l'état d'ébriété d'un utilisateur durant le mois)

# Technologies utilisées
## Frontend
Nous avons choisi d’utiliser la technologie Flutter. En effet Flutter est facile à prendre en main et elle permet d’accéder facilement aux capteurs grâce à des plugins. De plus notre application ayant une interaction importante avec les utilisateurs, l’interface doit être soigné ce qui est facile grâce à Flutter. 
Etant donné que Flutter permet de développer une application sur IOS et Android cela permet d'atteindre un public plus large à moindre coût. C'est un framework simple d'accès pour le développement ce qui est aussi intéressant.
## Hébergement des données/serveur 
En ce qui concerne l'hébergement des données nous pensons utilisé un outil tel que alwaysdata qui est un serveur en ligne gratuit. Ce serveur permet de créer une API pour accéder aux données. Ou firebase qui permet un accés simple et rapide aux données.
## Backend 
Pour traité les données nous utiliserons directement Flutter qui permet aussi de faire de l’algorithmie simple avec les données que l'ont pourra récupérée grace a ses plugins. 

# GUI

![GUI1](https://github.com/CamilleLeRoux/ELIM2019-20/blob/master/GUI1.jpg)
![GUI2](https://github.com/CamilleLeRoux/ELIM2019-20/blob/master/GUI2.jpg)
![GUI3](https://github.com/CamilleLeRoux/ELIM2019-20/blob/master/GUI3.jpg)

Notre GUI sera couplée avec notre programme d'acquisition de mesures et collecte de données puisque Flutter permet de faire les deux facilement et proprement comme expliqué précédemment.

# Organisation du projet 
## Sprint 1
Pour le premier sprint nous souhaitons mettre en place une application basique. L'utilisateur pourra paramétrer son application, entré son prénom, l'horaire de sa soirée, le téléphone d'un ami ainsi que son adresse. Durant l'horaire indiqué l'utilisateur pourra lancer un test qui est celui de réécrire une phrase proposée. Les données seront stockées.
## Sprint 2
Le sprint 2 consiste a améliorer le test de la phrase, les phrases seront aléatoires grâce à une banque de données. Ce sprint sert aussi à ajouter deux autres tests. Le test du geste, où l'utilisateur doit effectuer le mouvement indiqué par l'application ainsi que le test de marcher droit. Les données seront stockées et traitées (enlever les bruits). 
## Sprint 3
Durant le sprint 3 nous souhaitons analyser les données utilisateurs grâce à du machine learning. Nous souhaitons afficher les tests de manière aléatoire et ajouter le test de la bille à toucher. Nous souhaitons aussi effectuer des expérimentations afin d'accumuler des données.
## Sprint 4
Le sprint 4 consiste a améliorer les paramétrages de l'application en demandant quelles applications doivent être bloquées. Nous souhaitons aussi ajouter les écrans de fins de test et améliorer nos algorithmes de machine learning.

Ces sprints sont découpés en tâches dans le github.