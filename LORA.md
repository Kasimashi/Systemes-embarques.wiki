# LoRA

LoRaWAN (**Lo**w **Ra**nge **W**ide **A**era **N**etwork - Réseau Étendue Longue Portée) est un protocole de communication radio qui constitue l'architecture du système et qui vous permet d'avoir **une transmission de données bas débit** mais surtout **longue portée** pour tous vos objets connectés, et **peu consommatrice d'énergie**. (exemple : capteur IoT communicant).

LoRa est le nom donné à la technologie de modulation des ondes radios sur laquelle sont basés les réseaux longue portée et bas débit LoRaWAN. Cette technologie a été créée par des ingénieurs français de la start-up grenobloise Cycleo. L'entreprise, fondée en 2009, a été rachetée en 2012 pour 21 millions de dollars par le spécialiste américain des semi-conducteurs Semtech. Le réseau LoRaWAN est né de cette acquisition. "LoRaWAN est un protocole tandis que LoRa fait référence à la couche physique du réseau".

![image](https://user-images.githubusercontent.com/62567511/219869646-634ec9be-eeae-4e3e-ad76-69a36e51b064.png)


## Caractéristique

- Il émet en France sur la bande de fréquence 868 mégahertz. Le signal radio est émis sur une grande largeur spectrale, pour limiter au maximum le risque d'interférence avec des signaux parasites.
- Un objet connecté en LoRaWAN peut envoyer un message à une borne située à une distance d'environ 1 kilomètre en zone urbaine et à 20 kilomètres dans une zone rurale plane. 
- Elle peut faire transiter entre 0,3 et 50 kilobits par seconde (le débit du réseau s'adapte à chaque objet pour ne pas grignoter trop de bande passante.

### Caractéristique des devices LoRa
Il faut respecter les paramètres LoRa dans le tranceiver et le receiver à savoir : 
- Channels (Canal)
- Bandwidth (Bande passante)
- Coding Rate (Facteur de redondance : permet de corriger des erreurs sans à avoir à retransmettre une trame)
- Spreading Factor

Cependant il faut respecter le 1% de Duty Cycle. (Si on transmet pendant 1s on ne doit plus transmettre pendant 99s).

### La modulation LoRA

Le procédé de modulation est emprunté à la technologie RADAR, et consiste à élaborer, pendant la durée de transmission de chaque symbole, une onde sinusoïdale su(t) présentant, autour d’une fréquence porteuse fc, une variation linéaire de fréquence. Cette onde sinusoïdale dont la fréquence varie linéairement en fonction du temps est appelée CHIRP (Compressed High Intensity Radar Pulse). On distingue les Upchirps, pour lesquels la fréquence croit linéairement au cours du temps, des Downchirps pour lesquels la fréquence décroit linéairement

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/34ed2c02-a426-40ed-9fa4-5bcfa194780e)



## Paserelle / Gateway LoRaWAN

![image](https://user-images.githubusercontent.com/62567511/219869924-4237d6c9-2603-44be-b192-3780bdb7832c.png)

# Référence

https://www.youtube.com/watch?v=j0ONEdkOm28

