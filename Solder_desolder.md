# Assemblage d'une carte électronique à la main

## Avant de commencer

### Le matériel 

Il vous faudra un peu de matériel.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/c92bae6a-8bef-4546-8eb0-6aff10ddce19)

- Fer à souder
- Etain sans plomb (0.8mm)
- Multimètre
- Tourne vis électronique
- Pince à épiler ESD (Electrostatique)
- Pince coupante
- Un microscope vidéo industriel ou loupe (binoculaire) / loupe . (optionnel)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/fb6aff69-6ae5-49a2-8579-427273a3af6f)

- Un tapis ESD (optionnel)
- Du flux (recommandé)
- Pompe à dessouder (recommandé)
- Un médiator (optionnel) (à piquer à sa petite soeur qui fait de la guitare) permet d'ouvrir une coque de téléphone (car assez fin)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/ddadd0e4-a4f2-456d-ae4c-fc2f414905ce)

### La préparation

- Identifier le numéro et les composants suivants la liste des composants fournie (BOM : Bill of Material)
- Vérifier la valeur des résistances au multimètre.
- Vérifier la polarité et comment se monte les composant en avance

### Quel type d'étain pour l'électronique

Les composants électroniques résiste jusqu'à un certain point à la chaleur, de l'**étain AVEC plomb** (210 degrés) est préférable à l'étain sans plomb car sa température de fusion est plus faible que celui sans plomb.

### Le fer à souder

L'extrémité d'un fer à souder est appelé "pan" , préférez un pan biseauté. (Permet un meilleur transfert de chaleur)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/b6e0c71d-b0be-4f70-b83a-fdaa87e5598b)

Si l'étamassion se fait mal sur une piste il faut augmenter la température du fer à souder.
Cependant il est aussi possible de mélanger avec un autre type d'étain qui a une température de fusion plus basse. 

Au bout d'un moment il peux arriver que la soudure fasse une "une pointe" qui suit le fer quand on le retire.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/86da1d81-9798-41b6-ad5e-d3f9cdbc5c2f)

Dans le fil d'étain il y a à cœur du flux qui permet d'empêcher le contact avec l'oxygène et la soudure. Qui permet de faire une couche protectrice du métal liquide sur l'air. Cependant plus on chauffe la soudure plus le flux s'évapore et ce qui créer "cette pointe". Pour remédier à cela il faut rajouter un peu de flux.

### Le flux

Le flux ou Pâte de flux aide à la diffusion de la chaleur.

https://youtube.com/shorts/_P9Kl3c9CXU?si=y23DpoU8LyorOXoV

### Pistolet à air chaud

Permet de chauffer une surface

### La tresse à dessouder

Sert à nettoyer une soudure , par absorption.

### Pâte à souder

Mélange d'étain et de flux "sous forme de micro bille".

### Nettoyage

Alcool Isopropanol avec brosse à dent pour le nettoyage des soudures.
Alcool Isopropylique 
Nettoyage ultra son.

## Le soudage/ La brasure

Une belle soudure est une soudure "brillante".

### Composant traversants

- Vissez les broches du composant dans les trous de montage correspondants afin que le composant s'adapte uniformément et fermement sur la carte PCB.
- Soudez les broches des composants sur la carte PCB avec de la soudure, les joints de soudure doivent être pleins d'étain mais pas trop.
- Coupez les épingles en excès avec une pince coupante.

### Composant CMS (Monté en surface).

#### Composant de taille moyenne à grande

Si l'écartement entre les pattes n'est pas trop petit :  (Utiliser une pan biseauté)
- Placer de l'étain (privilégier du sans plomb 0.8mm avec un fer à 230°C) sur une patte du composant (généralement en haut à droite).
- A l'aide d'une pince à épiler (ESD de préférence) placer le composant et chauffer l'étain préalablement placé pour fixer le composant. 
- Placer de l'étain sur la patte opposée. Pour figer le composant.
- Placer une goutte d'étain sur le reste des pattes et effectuer un mouvement de bas en haut pour appliquer l'étain sur toutes les pattes

Attention si vous chauffez trop le flux s'évapore et va vous compliquer la tâche ...

#### Composant plus petit

Utiliser du flux, de la pâte à souder et un pistolet à air chaud

https://youtube.com/shorts/oYvlWIE9Ajc?si=-5bMH-2as6sHmMuI

## Le désoudage

### Composant CMS

Pistolet à air chaud + flux + pince.

### Composant traversant

Fer à souder et tresse

