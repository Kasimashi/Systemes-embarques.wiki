# LoRA
[https://lora-alliance.org/about-lorawan/](https://lora-alliance.org/about-lorawan/)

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




### Caractéristique des devices LoRa
Il faut respecter les paramètres LoRa dans le tranceiver et le receiver à savoir : 
- Channels (Canal)
- Bandwidth (Bande passante)
- Coding Rate (Facteur de redondance : permet de corriger des erreurs sans à avoir à retransmettre une trame)
- Spreading Factor

Cependant il faut respecter le 1% de Duty Cycle. (Si on transmet pendant 1s on ne doit plus transmettre pendant 99s).

### La modulation LoRA

Le procédé de modulation est emprunté à la technologie RADAR, et consiste à élaborer, pendant la durée de transmission de chaque symbole, une onde sinusoïdale $su(t)$ présentant, autour d’une fréquence porteuse $fc$, une variation linéaire de fréquence. Cette onde sinusoïdale dont la fréquence varie linéairement en fonction du temps est appelée CHIRP (Compressed High Intensity Radar Pulse). On distingue les Upchirps, pour lesquels la fréquence croit linéairement au cours du temps, des Downchirps pour lesquels la fréquence décroit linéairement

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/34ed2c02-a426-40ed-9fa4-5bcfa194780e)

Exemple de Chirps sur SDRSharp : 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/cbccf1b5-fdee-4a4c-a7fa-462d3eec2317)


Dans le cas de la modulation LoRa, ce sont des Upchirps qui sont élaborés, d’où la désignation du signal modulé $su(t)$. Dans les chronogrammes ci-dessous, en supposant que les symboles à transmettre soient codés sur 8 bits (0 à 255), on transmet avec une vitesse de modulation de 1 kBauds, le message m(t) constitué des 8 symboles successifs 0, 0, 64, 128, 192, 128, 0 et 192 : 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/c361c618-e536-445c-a60c-886d45684abd)

Le codage de l’information consiste, à l’instant de transmission d’un nouveau symbole, à faire
commencer le chirp avec une fréquence f dont la valeur est fonction de la valeur du symbole n.



## Passerelle / Gateway LoRaWAN

![image](https://user-images.githubusercontent.com/62567511/219869924-4237d6c9-2603-44be-b192-3780bdb7832c.png)

# Référence

https://www.youtube.com/watch?v=j0ONEdkOm28

