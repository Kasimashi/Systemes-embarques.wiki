## Les cookies

![image](https://user-images.githubusercontent.com/62567511/219305433-c5adbaca-bf29-4af5-a8ba-eccde1d1909c.png)

Les cookies sont des fichiers stockés dans l'ordinateur de l'utilisateur et plus précisément au niveau du navigateur. Qui permettent de stocker des informations d'authentification, des préférences d'un site, ou bien encore un panier de course.
A chaques fois qu'un utilisateur va interférer avec un navigateur, il va donner des informations au webserver. Chaques cookies est différents suivants les sites ainsi les cookies valable sur un site ne sont pas valable sur un autre. 

## Une session

Une session peux être considéré comme un stockage de l'information cette fois coté serveur.
A la place de stocker des cookies coté client, on utilise un identifier unique coté client appelé "session id". Cette id de session est passée à chaques requêtes HTTP et permet au serveur de retrouver les valeurs stockés.

Une session créer un fichier dans un dossier temporaire sur le serveur.
Une session termine quand l'utilisateur quitte le site, le serveur va dans ce cas terminer la sessions dans un temps prédéfini, en général dans les 30 mins.

