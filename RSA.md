# RSA

Le premier algorithme de chiffrement à clé publique (chiffrement asymétrique) a été développé par R.Merckle et M.Hellman en 1977. Il fut vite rendu obsolète grâce aux travaux de Shamir, Zippel et Herlestman, de célèbres cryptanalistes.

En 1978, l'algorithme à clé publique de Rivest, Shamir, et Adelman (d'où son nom RSA) apparaît. Cet algorithme servait encore en 2002 à protéger les codes nucléaires de l'armée américaine et russe.

![image](https://user-images.githubusercontent.com/62567511/219819607-06bf5b11-1a8f-4a5e-920a-2e7b6e848d5d.png)


## Fonctionnement

Le fonctionnement du cryptosystème RSA est basé sur la difficulté de factoriser de grands entiers.
Appelons Alice l'émettrice et Bob le récepteur du message.

Pour qu'Alice puisse communiquer de façon asymétrique il lui faut créer sa paire de clef pour cela elle choisit: 
- **deux nombres premiers p et q**
- **d un entier tel que $d<\phi$ et que d soit premier avec** $\phi$ 

$\phi$ est l'indicatrice d'Euler : $\phi = (p-1)*(q-1)$ .

Le nombre $d$ constitue ainsi la clé privée.

La clé publique est alors le doublet $(n,e)$ créé à l'aide de la clé privée par les transformations suivantes :

Attention $d^{-1}$ correspond à l'algorithme d'Euclide étendu !

$(n,e) = (pq, d^{-1} mod(\phi))$

_Rappel :_ 
- $pgcd(d,\phi(n)) = 1$ _signifie que d et_ $\phi$ _sont premiers entre eux._
- _Un nombre premier est un nombre que l'_**on peux diviser par 1 ou par lui même**
- _Pour trouver un nombre premier on peux utiliser le crible de Sundaram, Le crible d'Eratosthène , etc ..._

⚠️ Utiliser p et q identique est une très mauvaise idée, car la factorisation devient triviale $n = p^2$ , mais dans ce cas particulier, noter que $\phi$ se calcule $\phi = (p − 1)^2$

⚠️ Les clés sont renouvelées régulièrement afin d'éviter tous risques de divulgation de la clé privée. Il est indispensable de ne jamais utiliser plusieurs fois la même valeur de p ou q pour éviter des attaques par recherche de PGCD.

## Euclide Etendu


## Example

- Chiffrement : 

Chiffrer le message "RSA" (encodé 82,83,65 en décimal) avec la clé publique $(n,e) = (1022117,101)$
Soit $C$ le message chiffré : 

$C = 828365^{101} mod (1022117) = 436837$

Donc le message chiffré est 436837.

- Déchiffrement : 

Déchiffrer le message $C=436837$ avec la clé publique $(n,e) = (1022117,101)$ et la clé privée $d = 767597$
soit D le message déchiffré :

$D = 436837^{767597} mod (1022117) = 828365$

828365 est le message clair (soit les lettres "RSA")


## Le Certificat RSA

Un certificat RSA est un fichier texte contenant les données utiles à un échange cryptographique par RSA. 

Il existe 2 types de certificat : 

- Le certificat public, qui commence par `-----BEGIN PUBLIC KEY-----` et qui contient les valeurs des clés publiques N et e . 
- Le certificat privé, qui commence par `-----BEGIN RSA PRIVATE KEY-----` et qui contient toutes les valeurs : N , e , d , q et p . 
Ce fichier est généralement conservé précieusement et ne doit jamais être divulgué.

