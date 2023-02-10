# L’interface socket
## Définition

« La notion de socket a été introduite dans les distributions de Berkeley (un fameux système de type UNIX, dont beaucoup de distributions actuelles utilisent des morceaux de code), c’est la raison pour laquelle on parle parfois de sockets BSD (Berkeley Software Distribution). Il s’agit d’un modèle permettant la communication inter processus (IPC- Inter Process Communication) afin de permettre à divers processus de communiquer aussi bien sur une même machine qu’à travers un réseau TCP/IP. »

C'est une interface de programmation qui est très utilisé pour la communication réseau et qui est intégrée dans le noyau.

### Utilisation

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

### Modèle
_Rappel : une socket est un point de communication par lequel un processus peut émettre et recevoir des données._

![image](https://user-images.githubusercontent.com/62567511/218140546-4bc619d6-6be7-4bd6-8b2e-513fa1d1a6af.png)

📝 Ce point de communication devra être relié à une adresse IP et un numéro de port dans le cas des protocoles Internet.
Une socket est communément représentée comme un point d’entrée initial au niveau TRANSPORT modèle à couches DoD dans la pile de protocole.

![Exemple de processus TCP et UDP](https://user-images.githubusercontent.com/62567511/218140945-e437b01d-7d08-4bca-911f-e9dddd40443d.png)

### Couche transport

_Rappel : la couche Transport est responsable du transport des messages complets de bout en bout (soit de processus à processus) au travers du réseau._

En programmation, si on utilise comme point d’entrée initial le niveau TRANSPORT, il faudra alors choisir un des deux protocoles de cette couche :
- TCP(Transmission Control Protocol) est un protocole de transport fiable, en mode connecté (RFC 793).
- UDP(User Datagram Protocol) est un protocole souvent décrit comme étant non-fiable, en mode non-connecté (RFC 768), mais plus rapide que TCP.

 ## Numéro de ports

_Rappel : un numéro de port sert à identifier un processus (l’application) en cours de communication par l’intermédiaire de son protocole de couche application (associé au service utilisé, exemple : 80 pour HTTP)._

📝 Pour chaque port, un numéro lui est attribué (codé sur 16 bits), ce qui implique qu'il existe un maximum de 65 536 ports (216) par machine et par protocoles TCP et UDP.

L’attribution des ports est faite par le système d’exploitation, sur demande d’une application. Ici, il faut distinguer les deux situations suivantes :– cas d’un processus client : le numéro de port utilisé par le client sera envoyé au processus serveur. Dans ce cas, le processus client peut demander à ce que le système d’exploitation lui attribue n’importe quel port, à condition qu’il ne soit pas déjà attribué.– cas d’un processus serveur : le numéro de port utilisé par le serveur doit être connu du processus client. Dans ce cas, le processus serveur doit demander un numéro de port précis au système d’exploitation qui vérifiera seulement si ce numéro n’est pas déjà attribué.

📝 Une liste des ports dits réservés est disponible dans le fichier `/etc/services` sous Unix/Linux.

### Caractéristiques des sockets

_Rappel : les sockets compatibles BSD représentent une interface uniforme entre le processus utilisateur (user) et les piles de protocoles réseau dans le noyau (kernel) de l’OS._

Pour dialoguer, chaque processus devra préalablement créer une socket de communication en indiquant :
- le **domaine** de communication : ceci sélectionne la famille de protocole à employer. Il faut savoir que chaque famille possède son adressage. Par exemple pour les protocoles Internet IPv4, on utilisera le domaine PF_INET ou AF_INET et AF_INET6 pour le protocole IPv6.

- le **type** de socket à utiliser pour le dialogue. Pour PF_INET, on aura le choix entre : SOCK_STREAM (qui correspond à un mode connecté donc TCP par défaut), SOCK_DGRAM (qui correspond à un mode non connecté donc UDP) ou SOCK_RAW (qui permet un accès direct aux protocoles de la couche Réseau comme IP, ICMP, ...).

- le **protocole** à utiliser sur la socket. Le numéro de protocole dépend du domaine de communication et du type de la socket. Normalement, il n’y a qu’un seul protocole par type de socket pour une famille donnée (SOCK_STREAM − →TCP et SOCK_DGRAM −→ UDP). Néanmoins, rien ne s’oppose à ce que plusieurs protocoles existent, auquel cas il est nécessaire de le spécifier (c’est la cas pour SOCK_RAW où il faudra préciser le protocole à utiliser).

⚠️ Une socket appartient à une famille. Il existe plusieurs types de sockets. Chaque famille possède son adressage.

## Programmation socket TCP (Linux)

L’échange entre un client et un serveur TCP peut être schématisé de la manière suivante:

![image](https://user-images.githubusercontent.com/62567511/218146283-49f434fd-b953-4f1e-ac76-7f9ca7d4a057.png)

Pour illustrer nos propos il faudra donc écrire deux codes : le code serveur et le code client.

Pour les deux codes il faudra : 
Pour créer une socket on utilisera l'appel système `socket()`. (Se référencer au man de socket)

Le prototype de la fonction est la suivante `int socket(int domain, int type, int protocol);`

- On souhaite créer une socket dans le **domaine** IPV4 il faudra donc utiliser `AF_INET`
- On souhaite créer une socket TCP il faudra donc utiliser une socket du **type** : `SOCK_STREAM`
- On souhaite créer une socket TCP il faudra donc utiliser une socket avec le **protocol** : `IPPROTO_TCP`

On écrira alors : `socketDescriptor = socket(AF_INET,SOCK_STREAM,IPPROTO_TCP);`

Ensuite les appels `connect()` côté client et `bind()/accept()` coté serveur sont basés sur l'utilisation **d'une structure d'adresse pour identifier les bouts de communications.**

Il faut savoir que l’adressage des processus (local et distant) dépend du domaine de communication (cad la famille de protocole employée). Ici, nous avons choisi ledomaine AF_INET pour les protocoles InternetIPv4. Dans cette famille, un processus sera identifié par:
- Une adresse IPV4
- Un numéro de port

L'interface socket propose une structure d'adresse générique : 
```
struct sockaddr
{
  unsigned short int sa_family;
  unsigned char sa_data[14];
}
```
Le domaine AF_IINET utilise une structure compatible : 
```
/* Structure used to store an IPv4 address */
struct in_addr
{
    u_long s_addr; /* 32bit netid/hostid address in network byte order */
};

struct sockaddr_in
{
    u_char          sin_family; /* AF_INET */
    u_short         sin_port;   /* Numero de port */
    struct  in_addr sin_addr;   /* IPV4 Addr : 32bit netid/hostid in network byte order */
    char            sin_zero[8];/* unused : ajustement pour être compatible avec sockaddr */
};
```


Il suffit donc d’initialiser une structure sockaddr_in :
- pour le client : avec les informations distantes du serveur (adresse IPv4 et numéro de port) pour l’appel connect().
- pour le serveur : avec les informations locales du serveur (adresse IPv4 et numéro de port) pour l’appel bind(). 

Pour écrire ces informations dans la structure d’adresse, il faudra utiliser :
- inet_aton() pour convertir une adresse IP depuis la notation IPv4 décimale pointée vers une forme binaire (dans l’ordre d’octet du réseau)
- htons() pour convertir le numéro de port (sur 16 bits) depuis l’ordre des octets de l’hôte vers celui du réseau

⚠️ L'ordre des octets du réseau est en fait big-endian. Il est donc plus prudent d'appeler des fonctions qui respectent cet ordre pour coder des informations dans les en-têtes des protocoles réseaux.


```
	int descripteurSocket;
	descripteurSocket=socket(PF_INET,SOCK_STREAM,0);
	if(descripteurSocket<0) { 
		perror("socket");//Affichelemessaged’erreur 
		exit(-1);//Onsortenindiquantuncodeerreur 
	} 

	struct sockaddr_in pointDeRencontreDistant; 
	socklen_t longueurAdresse; 
	// Obtient la longueur en octets de la structure 
	sockaddr_in longueurAdresse = sizeof(pointDeRencontreDistant);
	 // Initialise à 0 la structure sockaddr_in 
	memset(&pointDeRencontreDistant, 0x00, longueurAdresse); 
	// Renseigne la structure sockaddr_in avec les informations du serveur distant

	pointDeRencontreDistant.sin_family = PF_INET;
	 // On choisit le numéro de port d’écoute du serveur 
	pointDeRencontreDistant.sin_port = htons(IPPORT_USERRESERVED); // = 5000
	 // On choisit l’adresse IPv4 du serveur 
	inet_aton("192.168.52.2", &pointDeRencontreDistant.sin_addr); // à modifier selon ses besoins

	//ferme la ressource avant de quitter 
	close(descripteurSocket);
	return 0; 
}
```

