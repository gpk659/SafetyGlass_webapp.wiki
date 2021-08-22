Bienvenue sur le SafetyGlass_webapp wiki!

1. La liste des points d'améliorations : 
 * Mise en place d'une authentification MFA (Authentification multifacteurs).
 * Pouvoir importer une liste vers la base de donnée directement depuis l'application (code mis en place en local mais pas eu le temps de mettre en place sur le serveur).

2. Aspects du projet particulièrement intéressants, difficiles, conséquents, dont je suis fiers
> Je suis fier d'avoir pu développer l'application de A à Z tout seul avec mes connaissances en développement web. L'intégration avec des nouvelles technologies ne fut pas toujours simple mais j'ai parvenu à y arriver. J'ai également pu avoir une première experience avec un client qui me sera bénéfique dans mon travail (consultance).

3. Description du projet

> Concernant le choix de mon projet, j’ai décidé de défendre une application web que j’ai personnellement mis en place pour un client/entreprise. Il s'agit d'une application web de gestion et optimisation de stock de verres Pyrobel en production. Il s’agit de l’entreprise SafetyGlass qui produit du verre et qui se situe à Fleurus.

4. Backlog avec US ordonnées par ordre d'importance

Voir rapport


5. Intéraction avec le client

> Les intéractions avec le client se sont bien passées. Nous avions établis plusieurs objectifs à atteindre et pour chaque objectifs nous avons fait des retrosprectives pour évaluer les améliorations/changements à effectuer.

6. La listes des technologies utilisées et intégrées dans la projet
> Intégration d'une base de donnée Mysql avec un serveur web/php. 
Intégration du language web (notamment php,jquery, mysql).
Mise en place d'un VPS (Virtual Private Server).
Dns bind pour pouvoir rendre le site accessible via un nom de domaine.

7. Schémas

https://github.com/gpk659/SafetyGlass_webapp/blob/main/backupfiles/shemadb.pdf

8. Utilisation de git

> J'ai personnelement utilisé git comme moyen de versionning. Aussi comme moyen de sauvegardes pour pouvoir conserver mes données en cas de problème hardware. Et en dernier lieu pour pouvoir documenter mon projet en créant un wiki et mode d'emploi.

9. Lien trello 

> https://trello.com/b/nWs1vnS4/webapp

10. Lien clockify 

> https://clockify.me/shared/6122418ec16709305ef5beb7


12. Explications de ce qui a été réalisé pour la configuration serveur

> Installation d'un serveur VPS. Pour s'y connecter j'ai mis en place un système de connexion avec des clés privées et publiques pour renforcer la sécurité.
J'ai ensuite installer un serveur web apache avec l'ajout du serveur php pour pouvoir intéragir avec une base de donnée.
Installation de mariadb pour pouvoir mettre en place et configurer une base de donnée.
Configuration d'un firewall pour protéger le serveur.
Installation et configuration du server dns bind pour pouvoir rendre le site accessible via un nom de domaine et nom via l'adresse ip du serveur.


13. Votre approche d'un point de vue légal et GDPR

> Concernant le GDPR, il n'y a aucune données qui sont récuperés. 
