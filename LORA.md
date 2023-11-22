# LoRA

LoRaWAN (**Lo**w **Ra**nge **W**ide **A**era **N**etwork - Réseau Étendue Longue Portée) est un protocole de communication radio qui constitue l'architecture du système et qui vous permet d'avoir **une transmission de données bas débit** mais surtout **longue portée** pour tous vos objets connectés, et **peu consommatrice d'énergie**. (exemple : capteur IoT communicant).

LoRa est le nom donné à la technologie de modulation des ondes radios sur laquelle sont basés les réseaux longue portée et bas débit LoRaWAN. Cette technologie a été créée par des ingénieurs français de la start-up grenobloise Cycleo. L'entreprise, fondée en 2009, a été rachetée en 2012 pour 21 millions de dollars par le spécialiste américain des semi-conducteurs **Semtech**. Le réseau LoRaWAN est né de cette acquisition. "LoRaWAN est un protocole tandis que LoRa fait référence à la couche physique du réseau".

![image](https://user-images.githubusercontent.com/62567511/219869646-634ec9be-eeae-4e3e-ad76-69a36e51b064.png)


## Caractéristique

- Il émet en France sur la bande de fréquence 868 mégahertz. Le signal radio est émis sur une grande largeur spectrale, pour limiter au maximum le risque d'interférence avec des signaux parasites.
- Un objet connecté en LoRaWAN peut envoyer un message à une borne située à une distance d'environ 1 kilomètre en zone urbaine et à 14 kilomètres dans une zone rurale plane. 
- Elle peut faire transiter entre 0,3 et 50 kilobits par seconde (le débit du réseau s'adapte à chaque objet pour ne pas grignoter trop de bande passante.

### D'un point de vue hardware. 

D’un point de vue pratique, chaque objet connecté et chaque passerelle sont équipés d’un module Radio Fréquences tel que celui représenté ci-contre.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/5bec19b1-c7f4-4e30-8cd2-7445f8e8e940)

Celui-ci intègre au moins trois éléments fondamentaux.
- 1 : Il s’agit du microcontrôleur permettant de piloter le module RF (2).
- 2 : le module RF contient à la fois le processeur de bande de base (Transceiver), le modulateur IQ ainsi que l’étage RF.
- 3 : le connecteur SMA est destiné à recevoir l’antenne d’émission (de l’objet communicant vers la passerelle) et de réception (de la passerelle vers l’objet communicant). 

### La modulation LoRA

Le procédé de modulation est emprunté à la technologie RADAR, et consiste à élaborer, pendant la durée de transmission de chaque symbole, une onde sinusoïdale $su(t)$ présentant, autour d’une fréquence porteuse $fc$, une variation linéaire de fréquence. Cette onde sinusoïdale dont la fréquence varie linéairement en fonction du temps est appelée CHIRP (Compressed High Intensity Radar Pulse). On distingue les Upchirps, pour lesquels la fréquence croit linéairement au cours du temps, des Downchirps pour lesquels la fréquence décroit linéairement

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/700fce96-73b8-4b58-9d27-b7342b82241c)

Exemple de Chirps sur SDRSharp : 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/cbccf1b5-fdee-4a4c-a7fa-462d3eec2317)


Dans le cas de la modulation LoRa, ce sont des Upchirps qui sont élaborés, d’où la désignation du signal modulé $su(t)$. Dans les chronogrammes ci-dessous, en supposant que les symboles à transmettre soient codés sur 8 bits (0 à 255), on transmet avec une vitesse de modulation de 1 kBauds, le message m(t) constitué des 8 symboles successifs 0, 0, 64, 128, 192, 128, 0 et 192 : 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/c361c618-e536-445c-a60c-886d45684abd)

Le codage de l’information consiste, à l’instant de transmission d’un nouveau symbole, à faire
commencer le chirp avec une fréquence f dont la valeur est fonction de la valeur du symbole n.

#### Caractérisation du signal modulé $su(t)$

On propose ci-dessous la représentation de la fréquence fu du signal modulé su(t) en fonction du temps, correspondant à la transmission d’un symbole de valeur quelconque n : 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/7e8ad314-4979-409d-811d-ea93193d9f4d)

On note :
- $fu(t)$ (u pour Upchirp), la fonction représentative de l’évolution de la fréquence de l’upchirp
su(t) au cours du temps ;
- $ΔF$, l’excursion de fréquence de l’upchirp (dont la fréquence varie entre $fc-ΔF$ et $fc+ΔF$, ce
qui correspond à une variation de fréquence de $2ΔF$) ;
- $fx$, la fréquence à laquelle commence l’upchirp (instant t=0) ;
- $Ts$, la durée de transmission d’un symbole ;
- $tx$, l’instant où le chirp présente une discontinuité de fréquence.

On précise que dans ce qui suit, les symboles n à transmettre sont codés sur 8 bits (de 0 à 255). 

Objectif : exprimer les grandeurs fx et tx en fonction de la valeur n du symbole à transmettre
Si l’on reprend l’exemple de la page précédente, il apparait que :
- pour $n = 0$, $fx = fc-ΔF$, et $tx = Ts$ ;
- pour $n = 64$, $fx = fc-ΔF + ΔF/2 = fc - ΔF/2$, et $tx = 3Ts/4$ ;
- pour $n = 128$, $fx = fc-ΔF + ΔF = fc$, et $tx = Ts/2$ ;
- pour $n = 192$, $fx = fc-ΔF + 3ΔF/2 = fc + ΔF/2$, et $tx = Ts/4$

On démontre aisément que pour toute valeur de n comprise entre 0 et 255 :

$fx = fc - (128 - n)/128 \times ΔF$

et

$tx = (256 - n)/256 \times Ts$ 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/30298d38-39f4-45ee-955b-13f23da0ce96)

### Spécification de l'interface radio LoRa

Bien que la technologie de l’interface radio LoRa soit propriétaire, Semtech communique quandmême un certain nombre d’informations sur les caractéristiques du signal modulé $su(t)$.

_Bande de fréquence_

En Europe, l’interface radio LoRa utilise la bande de fréquence ISM (Industrielle, Scientifique et Médicale) dite Sub-GHz des 868 MHz (alors qu’aux Etats-Unis on utilise la bande des 915 MHz). 

_Largeur de bande BW ou encombrement spectral du signal modulé $su(t)$_
La variation de fréquence d’un chirp ($fmax-fmin$), que nous avons notée $2ΔF$, se note en anglais BW pour BandWidth, soit largeur de bande en français. La norme prévoit 3 valeurs de BW possibles : 125 kHz, 250 kHz et 500 kHz. En Europe, seules les largeurs de bande 125 kHz et 250 kHz sont utilisées. 

_Facteur d’étalement SF ou nombre de bits par symbole_

Le constructeur définit une grandeur notée SF pour Spreading Factor (facteur d’étalement en français), telle que $Ts = 2^{SF}/BW$, où Ts désigne la durée de transmission d’un symbole. Selon la norme, le facteur d’étalement SF peut prendre les 6 valeurs entières distinctes 7 à 12. **Le facteur d’étalement SF correspond également au nombre de bits transmis pendant la durée Ts**.

_Taux de codage CR de la donnée à transmettre_

Le constructeur ajoute au message $m(t)$ à transmettre des bits supplémentaires qui seront analysés en réception afin de détecter et de corriger d’éventuelles erreurs (technique classique dite FEC pour Forward Error Correction). Le nombre et la fréquence d’introduction de ces bits sont caractérisés par le taux de codage CR (pour Code Rate en anglais). Pour ce qui concerne la modulation LoRa, il est possible de sélectionner 4 valeurs de CR distinctes : 4/5, 4/6, 4/7 et 4/8. Ainsi, pour un taux de codage de 4/7, on introduit 7-4 = 3 bits redondants tous les 4 bits d’information utiles. Plus la valeur de CR est élevée, plus la communication est considérée comme robuste.
Et évidemment, plus la valeur du taux de codage CR est élevée, plus le nombre et la fréquence d’introduction de bits redondants sont élevés, et plus le débit binaire utile diminue. 

_Débit binaire de transmission Rb en bits/s_

La valeur du débit de transmission binaire, noté Rb (bit Rate en anglais) et exprimée en bits/s, est donnée par l’expression :

$R_{b} = SF * ( BW/2^{SF}) \times CR$ (en bits/s)

_Vitesse (ou rapidité) de modulation Rs en Bauds_

Puisque le facteur d’étalement SF est égal au nombre de bits par symbole, on peut déduire de la relation précédente, la valeur de la vitesse de modulation notée Rs (symbol Rate) et exprimée en Bauds : 

$R_{s} = BW * ( BW/2^{SF}) \times CR$ (en bauds).

Les paramètres BW, SF et CR sont programmables, au niveau du module LoRa, et compte tenu des valeurs autorisées par la norme en Europe, on obtient 28 valeurs de débit de transmission utile, comprises entre 180 bits/s et 11 kbits/s. 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/abce4cf8-d08f-4aa4-8ab6-f1e756ade2cd)

_Portée de la transmission_

Le constructeur Semtech précise qu’à puissance d’émission constante, la portée du signal modulé est d’autant plus importante que le facteur
d’étalement est élevé, et propose, pour un taux de codage CR de 4/5, le diagramme ci-contre, permettant de caractériser l’impact du facteur d’étalement SF sur le débit utile de transmission Rb ainsi que sur la portée de la transmission.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/699e8de8-a095-40f7-b67c-5ed68b7443ed)

_Considérations énergétiques_

Comme indiqué précédemment, c’est lorsque le module LoRa transmet (ou reçoit) une donnée qu’il consomme le plus d’énergie, et par conséquent, pour réduire sa consommation énergétique, il faut faire en sorte de réduire au maximum la durée de transmission, c’est-à-dire transmettre avec un débit de transmission Rb le plus élevé possible. 

**On retiendra que le choix fait par le programmeur des 3 paramètres SF, BW et CR de la modulation**
**LoRa est forcément le résultat d’un compromis :**
**- plus le facteur d’étalement SF est élevé et plus le débit de transmission Rb est faible ;**
**- plus la largeur de bande BW est élevée et plus le débit de transmission Rb est élevé ;**
**- plus le taux de codage CR est faible, plus la transmission est robuste et plus le débit de transmission Rb est faible ;**
**- plus le débit de transmission Rb est élevé et plus la portée de la transmission est faible ;**
**- plus le débit de transmission Rb est élevé et plus la consommation énergétique est faible. **

Ce compromis peut être synthétisé par le graphe ci-contre. L’appellation LoRa pour Long Range prend ici tout son sens, puisque la portée de la transmission, en environnement dégagé (LOS en anglais pour Line Of Sight) peut aller jusqu’à 14 km ! 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/e7293f3b-0f6b-4e75-9ef6-94d3a35534c9)

Enfin précisons que le débit binaire de transmission d’un objet connecté Rb est auto-adaptatif :
lorsque la passerelle reçoit une donnée, elle procède à une mesure de niveau du signal reçu (RSSI) qu’elle transmet au serveur, lequel peut, le cas échéant, configurer en retour l’objet connecté avec une nouvelle valeur de facteur d’étalement SF, donc un nouveau débit Rb compatible avec la distance à laquelle il se situe de la passerelle. 

Si les spécifications de la modulation LoRa sont connues, en revanche, le constructeur Semtech ne dit absolument rien sur le procédé de démodulation (en réception). Il s’agit là d’une solution propriétaire ayant fait l’objet d’un dépôt de brevet sur laquelle il ne communique évidemment pas. Cependant, on trouve sur internet, y-compris dans le domaine universitaire supposé être sérieux et fiable, des éléments laissant à penser que la démodulation peut s’effectuer de deux manières : en multipliant le signal modulé su(t) réceptionné par l’antenne soit par un upchirp, soit par un downchirp. Nous envisageons dans ce qui suit ces 2 procédés.

### Caractéristique des devices LoRa

Il faut respecter les paramètres LoRa dans le tranceiver et le receiver à savoir : 
- Channels (Canal)
- Bandwidth (Bande passante)
- Coding Rate (Facteur de redondance : permet de corriger des erreurs sans à avoir à retransmettre une trame)
- Spreading Factor

Cependant il faut respecter le 1% de Duty Cycle. (Si on transmet pendant 1s on ne doit plus transmettre pendant 99s).

# LORAWAN

https://resources.lora-alliance.org/document/lorawan-specification-v1-0-2

## Format des packets

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/8e4045f7-a484-4af7-89f7-59900f94fe2e)

- Trame de couche physique : au niveau de la couche PHY 
  - une trame LoRa commence par un préambule. Outre la fonction de synchronisation, le préambule définit le schéma de modulation des paquets, modulé avec le même facteur d'étalement que le reste du paquet. Typiquement, la durée du préambule est de 12,25 Ts. 
  - Le préambule est suivi d'un en-tête PHY et d'un en-tête CRC qui, ensemble, ont une longueur de **20 bits** et sont codés avec le débit de code le plus fiable de , tandis que le reste de la trame est codé avec le débit de code spécifié dans l'en-tête PHY. L'en-tête PHY contient également des informations telles que la longueur de la charge utile et si le CRC de **16 bits** de la charge utile est présent dans la trame. Plus précisément, dans un réseau LoRa, seules les trames de liaison montante contiennent la charge utile CRC. La charge utile PHY contient une trame MAC

- Trame de couche MAC : le paquet traité dans la couche MAC se compose de : 
  - Une en-tête MAC (1bytes), L'en-tête MAC définit la version du protocole et le type de message, c'est-à-dire s'il s'agit d'une trame de données ou de gestion, si elle est transmise en liaison montante ou descendante, si elle doit être accusée de réception. L'en-tête MAC peut également indiquer qu'il s'agit d'un message spécifique au fournisseur.
  - Une charge utile MAC : Dans une procédure de jointure pour l'activation du nœud final, la charge utile MAC peut être remplacée par une demande de jointure ou des messages d'acceptation de jointure. 
  - Un code d'intégrité de message (MIC).  L'intégralité de la partie en-tête MAC et charge utile MAC est utilisée pour calculer la valeur MIC avec une clé de session réseau grâce à un AES CMAC (Nwk_SKey). La valeur MIC est utilisée pour empêcher la falsification des messages et authentifier le nœud final. 

- Paquet de couche application : la charge utile MAC gérée par la couche application se compose de : 
  - D'un en-tête de trame (**7-22bytes**)
  - D'un port de trame (**1 byte**) et d'une charge utile de trame. La valeur Frame Port est déterminée en fonction du type d’application. 
  - La valeur Frame Payload (**N Bytes**) est chiffrée avec une clé de session d’application (App_SKey). Ce cryptage est basé sur l'algorithme AES 128.

- Le "Frame Header" contient les informations suivantes:
  - "Device Address" **4 bytes** contient deux parties. Les 8 premiers bits identifient le réseau, les autres bits sont attribués dynamiquement lors de la connexion au réseau et identifient l'appareil dans un réseau.
  - "Frame Control" : **1 byte** pour les informations de contrôle du réseau, par exemple s'il faut utiliser le débit de données spécifié par la passerelle pour la transmission en liaison montante, si ce message accuse réception du message précédent, si la passerelle dispose de plus de données pour le mote.
  - "Frame Counter" **2 bytes** pour la numérotation séquentielle
  - "Frame Options" : **15 bytes** pour les commandes utilisées pour modifier le débit de données, la puissance de transmission et la validation de la connexion, etc.

## La sécurité en Lorawan

Il y a deux niveau de sécurités en ce qui concerne Lorawan
- Une clef AES-128-CBC bits NwkSKey (Network Session Key) utilisé pour assurer l'intégrité des données et l'authenticité. 
- Une clef AES-128 bits AppSKey (Application Session Key) utilisé pour la confidentialité. 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/999d2db9-893f-4164-ac61-bb5199c08d3a)

### Etablir une communication en LoraWan

Deux façon pour établir une connexion en LoraWan : 
- Joindre un réseau dynamiquement (OTAA (Over-The-Air Activation))
  - La procédure de JOIN est faites entre le end-device et le network server.
  - DevAddr est assigné au device, émis par le Network Server
  - Les clées de sécurités sont négociés à chaques activation.

- Hardcoded session (ABP (Activation by Personalization))
  - La procédure de JOIN n'est pas nécessaire
  - DevAddr et les clés de sécurités sont hardcodé dans le device. 

Avant de commencer une communications les informations suivantes sont nécessaires : **DevAddr, NwkSKey, AppSKey**
#### Over-The-Air Activation (OTAA)

Le device et le réseau échange une clef 128 bits AppKey. Quand le device envoi la demande de JOIN, l'AppKey est utilisé pour créer un Message Integrity Code (MIC), le serveur ensuite vérifie le MIC avec l'AppKey. Si le check est valid, le serveur créer deux nouvelles clées 128 bits : 
- The App Session key (AppSkey)
- The Network Session Key (NwkSkey).
Ces clefs sont envoyés au device en utilisant l'AppKey comme clé d'encryptions. Quand les clefs sont reçu le device decrypte et installe les deux clés de sessions. 

##### LoRaWAN 1.0.x
Dans LoRaWAN 1.0.x, la procédure de JOIN nécessite l'échange de deux messages MAC entre le EndDevice et le NetworkServer :

Avant l'activation, l'AppEUI, le DevEUI et l'AppKey doivent être stockés sur le endDevice. **L'AppKey **est une clé secrète AES-128 bits connue sous le nom de clé root (racine). La même AppKey doit être mise à disposition sur le Network Server sur lequel le périphérique final va s'enregistrer. 
Note : L'AppEUI et le DevEUI ne sont pas secrets et sont visibles par tous. L'**AppKey n'est jamais envoyé sur le réseau**.

Demande de JOIN
- Join-Request- from end device to the Network Server
  - **AppEUI **: Application Identifier
  - **DevEUI **: Le DevEUI est un identifiant global de périphérique final dans l'espace d'adressage IEEE EUI64 qui identifie de manière unique
20 le périphérique final.
  - **DevNonce **: Nombre aléatoire généré par le end device

  L'intégrité du message (4 bits) est assurée par le message integrity code (MIC) : il est calculé ainsi grâce à un CMAC: 

  $cmac=aes128cmac(AppKey,MHDR | AppEUI [ DevEUI | DevNonce)$
  
  $MIC = cmac[0..3]$

- Join-accept- from Network Server to the end device.
  - **AppNonce **: Valeur aléatoire donnée par le network server 
  - **NetID **: Network Identifier
  - **DevAddr **: End Device Address
  - **RxDelay **: Delais entre TX et RX
  - **CFList **: Channel Frequencies Optional List (Region specific)

  Les clefs dans le end device sont calculés ainsi : 
  
  $NwkSKey = aes128encrypt(AppKey, 0x01 | AppNonce | NetID | DevNonce | pad16)$
  $AppSKey = aes128encrypt(AppKey, 0x02 | AppNonce | NetID | DevNonce | pad16)$

  La valeur du MIC pour le join request lui est calculé ainsi grâce à un CMAC  : 
  $cmac = aes128cmac(AppKey,MHDR | AppNonce | NetID | DevAddr | DLSettings | RxDelay | CFList)$

  $MIC = cmac[0..3]$

  Le message de join-accept est encryptée en AES ECB : 

  $aes128decrypt(AppKey, AppNonce | NetID | DevAddr | DLSettings | RxDelay | CFList | MIC)$

Le schémas ci dessous montre la procédure de Over The Air Activation (OTAA).

```mermaid
sequenceDiagram
    EndDevice->>+NetworkServer: Join-Request (AppEUI,DevEUI,DevNonce)
    Note over EndDevice,NetworkServer: Not secured exchange
    loop Processes the Join-request
        NetworkServer-->>NetworkServer: session key generation (AppSKey,NwkSKey)
    end
    NetworkServer->>-EndDevice: Join-accept (AppNonce, NetID, DevAddr, RxDelay, CFList)
    Note over EndDevice,NetworkServer: Encrypted with AppKey
    loop Keeps NwkSKey
        NetworkServer->>ApplicationServer: AppSKey distribution
    end
    loop 
        EndDevice->>EndDevice: Session key generation (AppSKey, NwkSKey)
    end
    
```


#### Activation by Personalization (ABP)

Dans ce cas les clefs de sessions sont hard codé. Cette méthode est moins sécuritaire. 


# Référence
[https://lora-alliance.org/about-lorawan/](https://lora-alliance.org/about-lorawan/)
https://eduscol.education.fr/sti/sites/eduscol.education.fr.sti/files/ressources/pedagogiques/10864/10864-caracterisation-interface-radio-lor-vf.pdf
https://www.youtube.com/watch?v=j0ONEdkOm28

