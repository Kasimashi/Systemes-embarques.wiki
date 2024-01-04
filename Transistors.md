# Les Transistors

Les transistors de puissances sont équipés d'un dos en métal pour aider la dissipation de la chaleur créer par l'énergie électrique qui le traverse.

## Introduction

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/0542ba05-9792-47be-8a96-ea757fbc704b)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/702e4bc9-ae30-4489-a5ac-37c07d0944d5)

## Transistor Bipolaires

**Ce type de transistor se pilote en courant.**

Un transistor bipolaire est un dispositif électronique à base de semi-conducteur dont le principe de fonctionnement est basé sur deux jonctions PN, l'une en direct et l'autre en inverse.

Moyen mémo : N**P**N P**N**P : 
- P pour tension positive (passant)
- N pour négatif (passant)

## Transistor MOSFET

### Historique 

Le MOSFET a été conçu de façon théorique en 1920 par Julius Edgar Lilienfeld qui le breveta comme étant un composant servant à contrôler le courant. Cependant, la technologie nécessaire à sa construction ne fut pas disponible avant 1950. En effet, les caractéristiques du MOSFET requièrent des techniques de fabrication non disponibles à cette époque. L'avènement des circuits intégrés permit sa réalisation. Ainsi, M.M Atalla et Dawon Khang des laboratoires Bell construisirent le premier MOSFET en 1960 qui fera son apparition dans les circuits intégrés en 1963. Peu après, l'élaboration de la technologie CMOS assura le futur commercial et technologique du MOSFET en électronique intégrée

### Introduction

Acronyme de Metal Oxide Semiconductor Field Effect Transistor : C'est à dire Transistor à effet de champ à grille isolée.
Les MOSFET offrent les mêmes capacités que les transistors bipolaires mais sont contrôlés par la tension à la borne de la grille plutôt que par le courant, ce qui leur permet d'utiliser beaucoup moins d'énergie pour s'allumer.
De plus ils sont plus petit et simple à fabriquer. 

**Ce type de transistor se pilote en tension.**

Un transistor fonctionne comme tuyau (canal) qui laisse ou pas passer le courant suivant le courant qui arrive au niveau de la grille.
Si le courant est nul sur la base le transistor ne laisse pas passer le courant entre la source et le drain.
Plus le courant augmente plus les électrons pourront circuler entre la source et le drain : le courant passe.

Ils se divisent également en deux catégories : 
- les MOSFET à enrichissement. Ils sont les plus utilisés du fait de leur non conduction en l'absence de polarisation, de leur forte capacité d'intégration ainsi que pour leur fabrication plus aisée.
- les MOSFET à appauvrissement. Ceux-ci se caractérisent par un canal conducteur en l'absence de polarisation de grille ().canal conducteur en l'absence de polarisation de grille ().

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/58820b79-6deb-4289-bfc9-111b62629b47)

On distingue deux types de transistors MOSFET : ceux à canal P (**Flèche sortante**) et ceux à canal N (**Flèche rentrante**).
Leurs comportements diffèrent ensuite suivant s'il sont dopé P ou N : 
![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/7787449b-73ba-46e4-8719-e4fe37eaf5fe)

### MOSFETs à enrichissement

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/c6e75f89-277d-4723-9460-dbf2b38ca524)

**La flèche indique le sens de parcours des électrons à l'intérieur du transistor** (En opposition avec le courant $I_S$)

On peut tracer (ici pour un MOSFET N) tracer sa courbe caractéristique en fonction de $V_{GS}$ ($V_{GS} = V_G - V_S$)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/ad8b84f9-78fc-4b9d-8e86-c56c0bd7ef2f)

Cette caractéristique fait apparaitre 2 zones : 
- Une zone bloquée
- Une zone passante

Le point de "cassure" représente $V_{GS_{th}}$ qui est donnée par la datasheet du composant.
Par exemple pour le transistor IRLML6344 (https://www.infineon.com/dgdl/irlml6344pbf.pdf?fileId=5546d462533600a4015356689c44262c) on a une tension  $V_{GS_{th}} = 0.8V$: 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/97253df0-e491-47cd-aa85-ebd56fd95188)


![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/a596035e-5b4e-4856-8f0a-cf9993638a11)

## Références 

https://www.crepp.org/wp-content/uploads/2016/02/TEC.pdf