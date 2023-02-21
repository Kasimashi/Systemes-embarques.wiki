# Les types de fichiers sous Linux

On trouve plusieurs types de fichier sous Linux : on remarque aussi ceci dans l'interface utilisateur avec la coloration dans un terminal.
Pour connaitre le type de fichier on peux écrire sous linux la commande `file` ou encore `ls -l` qui nous informe de la nature du fichier.

![image](https://user-images.githubusercontent.com/62567511/219060187-08ac9e7c-4065-431b-93f0-7766f3d93f5a.png)

Pour les fichiers caractère et blocs , ces derniers sont associés à un pilote et une instance numéroté ainsi : 

![image](https://user-images.githubusercontent.com/62567511/220380582-3fc136cc-2262-4e73-a715-72b9a0f66aa6.png)



Type de fichier | Commande pour créer le fichier | Situé dans | Type de fichier dans la commande `ls` | Sortie de la commande `file`
-- | -- | -- | -- | --
Fichier régulier | touch | N’importe quel répertoire/dossier | – | PNG, ASCII text, Zip archive data, etc.
Fichier de répertoire | mkdir | C’est un répertoire | d | directory
Les fichiers blocs | fdisk | /dev | b | bloc special
Fichier de périphériques de caractères | mknod | /dev | c | character special
Fichiers de tuyaux | mkfifo | /dev | p | FIFO
Fichiers de liens de symboles | ln -s | /dev | l | symbolic link to <linkname>
Fichiers de socket | appel système socket() | /dev | s | socket

## Les fichiers réguliers

Les fichiers réguliers sont des fichiers ordinaires sur un système qui contient des programmes, des textes ou des données. Il est utilisé pour stocker des informations telles que du texte ou des images. Ces fichiers sont situés dans un répertoire/dossier. Les fichiers normaux contiennent tous les fichiers lisibles tels que les fichiers texte, les fichiers Docx, les fichiers de programmation, etc., les fichiers binaires, les fichiers image tels que JPG, PNG, SVG, etc., les fichiers compressés tels que ZIP, RAR, etc. 

## Les fichiers de répertoire

Le seul travail des fichiers de répertoire est de stocker les autres fichiers réguliers, les fichiers de répertoire et les fichiers spéciaux et leurs informations associées. Ce type de fichier sera indiqué en bleu avec des liens supérieurs ou égaux à 2. Un fichier répertoire contient une entrée pour chaque fichier et sous-répertoire qu’il héberge. Si nous avons 10 fichiers dans un répertoire, nous aurons 10 entrées dans le fichier répertoire. Nous pouvons naviguer entre les répertoires en utilisant la commande cd

## Les fichier spéciaux

### Les fichiers blocs

Un périphérique bloc représente un dispositif matériel qui lit ou écrit des données sous forme de blocs de taille fixe. Contrairement aux périphériques caractère, un périphérique bloc fournit un accès direct aux données stockées sur le périphérique. Un lecteur de disque est un exemple de périphérique bloc. Ces fichiers sont des fichiers matériels et la plupart d’entre eux sont présents dans /dev. 

La commande `lsblk` permet d'afficher une liste des périphériques bloc disponibles sur le système.

### Fichier de périphériques de caractères

Un périphérique caractère représente un dispositif matériel qui lit ou écrit en série un flux d'octets. Les ports série et parallèle, les lecteurs de cassettes, les terminaux et les cartes son sont des exemples de périphériques caractère.

### Fichier de tuyaux

L’autre nom de canal est un canal « nommé », parfois appelé FIFO. FIFO signifie « First In, First Out » et fait référence à la propriété selon laquelle l’ordre des octets entrants est le même à la sortie. Le « nom » d’un canal nommé est en fait un nom de fichier dans le système de fichiers. Ce fichier envoie des données d’un processus à un autre afin que le processus récepteur lise les données de la manière premier entré, premier sorti.

### Fichier symboliques

Un fichier de lien de symbole est un type de fichier sous Linux qui pointe vers un autre fichier ou un dossier sur votre appareil. Les fichiers de liens de symboles sont également appelés Symlink et sont similaires aux raccourcis de Windows. 

### Fichier socket

Un socket est un fichier spécial utilisé pour transmettre des informations entre les applications et permet la communication entre deux processus. Nous pouvons créer un fichier socket en utilisant l’appel système socket(). Un fichier de socket se trouve dans /dev du dossier racine ou vous pouvez utiliser la commande find / -type s pour rechercher des fichiers de socket.
