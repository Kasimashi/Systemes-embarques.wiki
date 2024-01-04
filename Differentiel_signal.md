# Les signaux différentiels 

Ce type de transport des signaux est largement utilisé pour l'USB, SATA, DALI (etc ...)
La signalisation différentielle symétrique est une méthode de transmission de signaux sur une paire torsadée. Elle consiste à envoyer sur un fil le signal et sur l'autre le signal inverse. On reconstitue le signal à l'arrivée en effectuant la différence des signaux.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/d80e0229-0f8f-4370-8e49-6d12458e7d8e)

Par exemple, si sur un fil 1 est codé par une tension de 5 V et 0 est codé par 0 V, alors sur l'autre fil 1 est codé par -5 V et 0 est codé par 0 V. À l'arrivée on fait la différence des signaux ; si la différence est 10 V, on a reçu un 1 ; si la différence est un 0, on a reçu un zéro.

Même si une perturbation électromagnétique dégrade le signal, la différence est inchangée. On réalise ainsi une **transmission relativement immune au bruit**

Exemple : Une tension parasite de 2 V est insérée dans le câble alors qu'on est en train de coder un 1 : le signal reçu va être 7 V et -3 V (au lieu de 5 V et -5 V). Cependant, la différence est inchangée ; elle vaut toujours 10 V, ce qui assure un décodage du 1 sans ambiguïté.
