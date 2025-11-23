# Varistors

Est une résistance variable souvent recouvert avec une couche d'époxyde : on le confond souvent avec un condensateur céramique par son apparence
Il contrôle sa résistance en fonction de la tension à laquelle ils sont exposés. 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/d3b83666-b5fc-4a30-a2cf-bdf8b9a7b1f7)

Connecté souvent en // à l'alimentation pour un circuit électrique délicat. 
Il protège le circuit contre les pointes de tension. 
Dans ce cas la varistances se comporte comme un fil et créer un court circuit hors du circuit principal et cette surtension doit être géré ailleurs par un fusible par exemple.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/77e82a0c-7138-4922-8e14-0a35621b4704)

Pour connaitre la valeur de la tension de seuil on procède souvent ainsi (il faut se référer à la datasheet la plupart du temps)
Attention la notation sur le composant peut changer !!

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/30c03c52-f4a3-48fc-90fa-a4bcfee0b328)

Dans le cas ci dessus on a une tension de seuil de 120V, c'est à dire que à partir de 120V que la varistance laissera passer un petit courant de 1mA. Suivant la courbe suivante : 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/f2cc6de3-a9bb-41e9-988d-162d8e602bd8)