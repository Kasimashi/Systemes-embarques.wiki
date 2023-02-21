# etc

Le répertoire /etc (**Editable Text Configuration**) contient la majorité des fichiers et sous-répertoires de configuration du
système. Ce répertoire ne doit pas contenir de fichiers exécutables. Les sous-répertoires
sont classés en fonction du type de configuration associé, par exemple :

• /etc/apache2 pour la configuration d'apache2 (Serveur web).

Plus généralement, le répertoire /etc/machin_truc contiendra les fichiers de configurations spécifiques à l’application machin_truc.

Ce répertoire renferme en particulier le fichier /etc/inittab contenant lui-même le nom du script de démarrage lancé par le processus /sbin/init ou son remplaçant, lui-même lancé par le noyau Linux.
On notera également que le répertoire /etc/rc.d contient les scripts de démarrage du système.


