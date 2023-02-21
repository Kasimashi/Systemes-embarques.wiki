# Le noyau Linux

Le code source du noyau linux est disponible sur [Github](https://github.com/torvalds/linux)

Nous pouvons donner une brève description des fichiers et sous-répertoires de l’arborescence du noyau. La description de certains sous-répertoires sera approfondie si nécessaire dans la suite.
- arch contient le code source spécifique des architectures matérielles comme x86, ppc,
alpha ou m68k.
- Documentation contient des fichiers de documentation au format.
- drivers contient l’arborescence des divers pilotes de périphériques.
- fs contient le code source des différents systèmes de fichiers, ou file-systems supportés
par le noyau. Nous pouvons citer par exemple ext2, vfat ou iso9660.
- include contient les fichiers d’en-tête C nécessaires à la compilation du noyau mais
également au développement d’applications.
- init contient le fichier principal main.c, contenant la fonction principale main(), du
noyau Linux.
- ipc contient le code source de la version des IPC System V du noyau Linux.
- kernel contient le code source des fonctions majeures du noyau comme la gestion des
tâches ou des processus.
- mm contient les fonctions de gestion de la mémoire ou memory-management.
- net contient le code source des différents protocoles réseau supportés par le noyau Linux. Nous pouvons citer ipv4, ipv6 ou x25.
- scripts contient le code source des outils de configuration du noyau.
- Makefile et Rules.make sont les fichiers utilisés par la commande make lors de la
compilation du noyau.
- sound contient dans le cas du noyau 2.6 les pilotes ALSA (Advanced Linux Sound
Archicture) désormais intégrés en standard aux sources du noyau.

![image](https://user-images.githubusercontent.com/62567511/220475804-b53cca9d-9bb1-474f-9a61-54cbc81601ab.png)


## Génération d'un nouveau noyau Linux

La génération d’un nouveau noyau passe par les phases suivantes :
- la configuration des options du noyau ;
- la génération des dépendances (uniquement en 2.4) ;
- la compilation du noyau statique ;
- la compilation des modules, si nécessaire.

Toutes les phases de génération du noyau passent par l’utilisation de la commande make, largement utilisée dans tous les développements Unix et même sur d’autres systèmes d’exploitation. Le principe de cet utilitaire est de comparer la date des fichiers résultats par rapport à celle des fichiers sources en fonction de règles définies dans un fichier de commande nommé par défaut Makefile. Cela permet de générer uniquement les fichiers résultats dont les sources ont été modifiées depuis la dernière génération.

