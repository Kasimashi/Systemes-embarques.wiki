# Définition

« La notion de socket a été introduite dans les distributions de Berkeley (un fameux système de type UNIX, dont beaucoup de distributions actuelles utilisent des morceaux de code), c’est la raison pour laquelle on parle parfois de sockets BSD (Berkeley Software Distribution). Il s’agit d’un modèle permettant la communication inter processus (IPC- Inter Process Communication) afin de permettre à divers processus de communiquer aussi bien sur une même machine qu’à travers un réseau TCP/IP. »

C'est une interface de programmation qui est très utilisé pour la communication réseau et qui est intégrée dans le noyau.

## Utilisation

Le développeur utilisera donc concrètement une interface pour programmer une application TCP/IP grâce par exemple :
- à l’API Socket BSD sous Unix/Linux ou
- à l’API WinSocket sous Microsoft ©Windows

L'accès aux documentations : 
Les pages man principales sous Unix/Linux concernant la programmation réseau sont regroupées dans le chapitre 7 :
- socket(7) : interface de programmation des sockets
- packet(7) : interface par paquet au niveau périphérique
- raw(7) : sockets brutes (raw) IPv4 sous Linux
- ip(7) : implémentation Linux du protocole IPv4
- udp(7) : protocole UDP pour IPv4
- tcp(7) : protocole TCP

⚠️ Pour accéder aux documentations associés cela se fera donc par la commande : `man 7 socket`
Pour Microsoft ©Windows, on pourra utiliser le service en ligne MSDN :
- Windows Socket 2 : [msdn.microsoft.com/en-us/library/ms741394(VS.85).aspx](msdn.microsoft.com/en-us/library/ms741394(VS.85).aspx)
- Les fonctions Socket : [msdn.microsoft.com/en-us/library/ms741394(VS.85).aspx](msdn.microsoft.com/en-us/library/ms741394(VS.85).aspx)

## Modèle
_Rappel : une socket est un point de communication par lequel un processus peut émettre et recevoir des données._

![image](https://user-images.githubusercontent.com/62567511/218140546-4bc619d6-6be7-4bd6-8b2e-513fa1d1a6af.png)

📝 Ce point de communication devra être relié à une adresse IP et un numéro de port dans le cas des protocoles Internet.
Une socket est communément représentée comme un point d’entrée initial au niveau TRANSPORT modèle à couches DoD dans la pile de protocole.

![Exemple de processus TCP et UDP](https://user-images.githubusercontent.com/62567511/218140945-e437b01d-7d08-4bca-911f-e9dddd40443d.png)

## Couche transport

_Rappel : la couche Transport est responsable du transport des messages complets de bout en bout (soit de processus à processus) au travers du réseau._

En programmation, si on utilise comme point d’entrée initial le niveau TRANSPORT, il faudra alors choisir un des deux protocoles de cette couche :
- TCP(Transmission Control Protocol) est un protocole de transport fiable, en mode connecté (RFC 793).
- UDP(User Datagram Protocol) est un protocole souvent décrit comme étant non-fiable, en mode non-connecté (RFC 768), mais plus rapide que TCP.

 ## Numéro de ports

_Rappel : un numéro de port sert à identifier un processus (l’application) en cours de communication par l’intermédiaire de son protocole de couche application (associé au service utilisé, exemple : 80 pour HTTP)._

📝 Pour chaque port, un numéro lui est attribué (codé sur 16 bits), ce qui implique qu'il existe un maximum de 65 536 ports (216) par machine et par protocoles TCP et UDP.

L’attribution des ports est faite par le système d’exploitation, sur demande d’une application. Ici, il faut distinguer les deux situations suivantes :– cas d’un processus client : le numéro de port utilisé par le client sera envoyé au processus serveur. Dans ce cas, le processus client peut demander à ce que le système d’exploitation lui attribue n’importe quel port, à condition qu’il ne soit pas déjà attribué.– cas d’un processus serveur : le numéro de port utilisé par le serveur doit être connu du processus client. Dans ce cas, le processus serveur doit demander un numéro de port précis au système d’exploitation qui vérifiera seulement si ce numéro n’est pas déjà attribué.

📝 Une liste des ports dits réservés est disponible dans le fichier `/etc/services` sous Unix/Linux.

## Caractéristiques des sockets

_Rappel : les sockets compatibles BSD représentent une interface uniforme entre le processus utilisateur (user) et les piles de protocoles réseau dans le noyau (kernel) de l’OS._

Pour dialoguer, chaque processus devra préalablement créer une socket de communication en indiquant :
- le **domaine** de communication : ceci sélectionne la famille de protocole à employer. Il faut savoir que chaque famille possède son adressage. Par exemple pour les protocoles Internet IPv4, on utilisera le domaine PF_INET ou AF_INET et AF_INET6 pour le protocole IPv6.

- le **type** de socket à utiliser pour le dialogue. Pour PF_INET, on aura le choix entre : SOCK_STREAM (qui correspond à un mode connecté donc TCP par défaut), SOCK_DGRAM (qui correspond à un mode non connecté donc UDP) ou SOCK_RAW (qui permet un accès direct aux protocoles de la couche Réseau comme IP, ICMP, ...).

- le **protocole** à utiliser sur la socket. Le numéro de protocole dépend du domaine de communication et du type de la socket. Normalement, il n’y a qu’un seul protocole par type de socket pour une famille donnée (SOCK_STREAM − →TCP et SOCK_DGRAM −→ UDP). Néanmoins, rien ne s’oppose à ce que plusieurs protocoles existent, auquel cas il est nécessaire de le spécifier (c’est la cas pour SOCK_RAW où il faudra préciser le protocole à utiliser).

⚠️ Une socket appartient à une famille. Il existe plusieurs types de sockets. Chaque famille possède son adressage.










