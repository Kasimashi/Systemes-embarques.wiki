# Le système de fichier sous Linux


Répertoire | Description
-- | --
/ | Répertoire "racine", point d'entrée du système de fichiers
/boot | Répertoire contenant le noyau Linux
/bin | Répertoire contenant les exécutables de base, comme par exemple cp, mv, ls, etc...
/dev | Répertoire contenant des fichiers spéciaux nommés devices qui permettent le lien avec les périphériques de la machine
/etc | Répertoire contenant tous les fichiers de configuration du système
/home | Répertoire contenant les fichiers personnels des utilisateurs
/lib | Répertoire contenant les librairies et les modules du noyau (/lib/modules)
/lost+found | Répertoire spécial contenant les fichiers abimés ou trouvés après un crash du disque dur. Il y en a un dans la racine de chaque partition Linux.
/media | Répertoire vide dans lequel on "montera" (cf ci-dessous) les médias externes (CD, disquette, clé USB)
/mnt | Répertoire vide dans lequel on "montera" (cf ci-dessous) d'autres systèmes de fichiers
/proc | Répertoire contenant des fichiers spéciaux représentant certaines caractéristiques matérielles ou certains paramètres du noyau.
/root | Répertoire personnel de l'administrateur
/sbin | Répertoire contenant les exécutables destinés à l'administration du système
/sys | Répertoire contenant des fichiers spéciaux représentant certaines caractéristiques matérielles ou certains paramètres du noyau.
/tmp | Répertoire contenant des fichiers temporaires utilisés par certains programmes
/usr | Répertoire contenant les exécutables des programmes (/usr/bin et /usr/sbin), la documentation (/usr/doc), et les programmes pour le serveur graphique (/usr/X11R6).
/var | Répertoire contenant les fichiers qui servent à la maintenance du système (les fichiers de logs notamment dans /var/log)
