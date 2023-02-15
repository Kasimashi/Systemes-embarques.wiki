# Les types de fichiers sous Linux

On trouve plusieurs types de fichier sous Linux : on remarque aussi ceci dans l'interface utilisateur avec la coloration dans un terminal.
Pour connaitre le type de fichier on peux écrire sous linux la commande `file` ou encore `ls -l` qui nous informe de la nature du fichier.

Type de fichier | Commande pour créer le fichier | Situé dans | Le type de fichier utilisant « ls -l » est indiqué en utilisant | Sortie de la commande `file`
-- | -- | -- | -- | --
Fichier régulier | touch | N’importe quel répertoire/dossier | – | Données d’image PNG, texte ASCII, données d’archive RAR, etc.
Fichier de répertoire | mkdir | C’est un répertoire | ré | Annuaire
Bloquer les fichiers | fdisk | /dev | b | Bloc spécial
Fichiers spéciaux | mknod | /dev | c | Caractère spécial
Fichiers de tuyaux | mkfifo | /dev | p | FIFO
Fichiers de liens de symboles | ln -s | /dev | je | Lien symbolique vers <linkname>
Fichiers de socket | appel système socket() | /dev | s | Socket

## Les fichiers réguliers

Les fichiers réguliers sont des fichiers ordinaires sur un système qui contient des programmes, des textes ou des données. Il est utilisé pour stocker des informations telles que du texte ou des images. Ces fichiers sont situés dans un répertoire/dossier. Les fichiers normaux contiennent tous les fichiers lisibles tels que les fichiers texte, les fichiers Docx, les fichiers de programmation, etc., les fichiers binaires, les fichiers image tels que JPG, PNG, SVG, etc., les fichiers compressés tels que ZIP, RAR, etc. 

## Les fichiers de répertoire

Le seul travail des fichiers de répertoire est de stocker les autres fichiers réguliers, les fichiers de répertoire et les fichiers spéciaux et leurs informations associées. Ce type de fichier sera indiqué en bleu avec des liens supérieurs ou égaux à 2. Un fichier répertoire contient une entrée pour chaque fichier et sous-répertoire qu’il héberge. Si nous avons 10 fichiers dans un répertoire, nous aurons 10 entrées dans le fichier répertoire. Nous pouvons naviguer entre les répertoires en utilisant la commande cd
