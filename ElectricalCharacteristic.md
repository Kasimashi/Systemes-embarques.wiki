# Les caractéristiques électrique d'un processeur

## Glossaire

- VCC : C=circuit signifie circuit, c'est-à-dire la tension connectée au circuit
- VDD : D=appareil signifie appareil, c'est-à-dire la tension de fonctionnement interne de l'appareil.
- VSS : la série S= signifie une connexion commune, se réfère généralement à la tension de la borne de terre commune du circuit
- VEE : alimentation en tension négative ; source(s) du tube à effet de champ
- VBAT : lorsqu'il est connecté à la broche VBAT à l'aide d'une batterie ou d'une autre source d'alimentation, le contenu du registre de sauvegarde peut être enregistré et le RTC maintenu lorsque VDD est éteint. Si aucune batterie externe n'est utilisée dans l'application, la broche VBAT doit être connectée à la broche VDD.
- VPP : Tension de programmation/effacement.
- GND : souvent désigné comme la base de référence de tension dans les circuits.
- La différence entre V et VA est : numérique vs analogique

## Les caractéristiques des Pins

Pour connaitre les caractéristiques technique du processeur il faut se référer à la datasheet dans le tableau "Electrical Characteristics" 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/1e65d2d0-a2db-4ce5-a2e0-357e76b5b3dd)

## GPIO en entrée

**Si on considère une pin en entrée :  **
Puisque nous considérons la situation dans laquelle une broche IO est configurée comme entrée, nous nous intéressons aux deux premières lignes du tableau. La première ligne a un paramètre nommé V IH . Ce paramètre indique les niveaux de tension requis pour un 1 logique.

Il y a deux colonnes importantes pour V IH , les colonnes Min et Max. La colonne Min nous indique que la tension minimale qui sera interprétée comme logique 1 est 0,65 de la tension d'alimentation. Si nous supposons que la tension d’alimentation est de 3,3 V, alors ce nombre est de 2,145 V. Cette valeur est appelée V IHMIN ,  ou la valeur minimale qui peut représenter la logique 1 lorsqu'une broche est configurée comme entrée.

La colonne max nous indique quelle est la tension maximale qui peut être fournie à la broche sans endommager la pièce. Cette valeur est de 5,5 V. Cela signifie que la broche est considérée comme tolérante au 5 V puisqu'une entrée de 5 V n'endommagera pas la pièce.

La deuxième ligne du tableau nous donne des informations sur la logique 0 ou V IL . La tension minimale pouvant être placée sur une broche IO est de 0,0 V. La tension maximale qui est toujours interprétée comme 0 logique est 0,35 de la tension d'alimentation, soit 1,155 V. Cette tension est appelée V ILMAX  ou la valeur maximale qui peut représenter le 0 logique lorsqu'une broche est configurée comme entrée.

Le diagramme ci-dessous visualise les tensions qui sont interprétées comme des 0 et 1 logiques lorsqu'une broche IO est configurée comme entrée. Toute tension supérieure à V IHMIN sera interprétée comme un 1 logique. Toute tension inférieure à V ILMAX sera interprétée comme un 0 logique. Une tension comprise entre ces valeurs, disons 1,5 V, est essentiellement inconnue. En tant que concepteur, nous ne pouvons pas prédire quelle valeur logique cette tension sera interprétée. Il s’agit d’une entrée de tension invalide qui entraînera très probablement un dysfonctionnement du système.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/ba00d746-e1c3-4808-ad2a-ae4a80744bdb)

## GPIO en sortie

Nous allons maintenant examiner une broche IO configurée comme sortie. Nous voulons déterminer quel niveau de tension le TM4C123 placera sur l'une de ses broches IO pour la logique 0 et la logique 1.

La ligne 4 nous indique que si la tension d'alimentation est de 3,3 V, une valeur logique de 1 générera un niveau de tension sur la broche spécifiée de 2,4 V ou plus. Cette valeur est appelée V OHMIN .

La ligne 5 nous indique que si la tension d'alimentation est de 3,3 V, une valeur logique de 0 sera garantie pour générer un niveau de tension sur la broche spécifiée inférieur à 0,4 V. Cette valeur est appelée V OLMAX .

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/ffbe9bdf-ffe3-4a07-9fe3-f0fbc7159631)


## Reference

https://ece353.engr.wisc.edu/gpio-pins/device-electrical-characteristics/