

Type de fichier | Commande pour créer le fichier | Situé dans | Le type de fichier utilisant « ls -l » est indiqué en utilisant | Sortie de la commande `file`
-- | -- | -- | -- | --
Fichier régulier | touch | N’importe quel répertoire/dossier | – | Données d’image PNG, texte ASCII, données d’archive RAR, etc.
Fichier de répertoire | mkdir | C’est un répertoire | ré | Annuaire
Bloquer les fichiers | fdisk | /dev | b | Bloc spécial
Fichiers spéciaux | mknod | /dev | c | Caractère spécial
Fichiers de tuyaux | mkfifo | /dev | p | FIFO
Fichiers de liens de symboles | ln -s | /dev | je | Lien symbolique vers <linkname>
Fichiers de socket | appel système socket() | /dev | s | Socket
