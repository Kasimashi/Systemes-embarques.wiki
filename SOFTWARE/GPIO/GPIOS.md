## Les GPIOs

GPIO signifie General Purpose Input/Output : ils font partis des périphériques. 
C'est le périphérique qui permet de contrôler les broches et qui permet de communiquer avec le monde extérieur.
Ces broches sont des sorties numériques (qui sortent uniquement 0 ou 5V) et qui permettent d'allumer des LEDs, de rajouter des bouttons poussoirs ou encore d'y insérer par exemple un clavier.

### Introduction

Le nombre de broche sur un processeur est assez limité, les broches du processeurs sont configurables par le software au démarrage pour accomplir différentes fonctions.
Ces broches GPIO permettent de fournir une grande flexibilité et une manoeuvre importante sur le design de la carte.

- L'entrée numérique qui permet de détecter si l'entrée du signal est haute ou basse en définissant un certain seuil.
- En sortie numérique pour controler la sortie de la broche. (0 ou 5V)
- Des fonctions analogues pour faire du DAC ou de l'ADC.
- D'autres fonctionalités plus complexes comme du PWM, un driver LCD, un timer input capture, une interruption externe, une interface USART, SPI, I2C et des communications USB.

Nous appelons cette dernière catégorie les AF pour alternates functions.
Le software permet de changer la fonction des GPIO au démarrage du logiciel.

Un port GPIO est un regroupement de broche GPIO, (typiquement 8 ou 16), qui partagent les mêmes données et registres de contrôles.

- Quand une broche GPIO est mise comme entrée numérique, la valeur binaire lue sur cette broche est stocké dans le ième bit du registre input data register (IDR).
Chaques bits dans l'IDR correspond à une entrée d'une broche différente appartenant au même port.
- Quand une broche GPIO est mise en sortie numérique, le bit i du registre output data register (ODR) permet de controler la sortie de la broche.
Par conséquent, 1 broche correspond à 1 bit.
- Tout les broches GPIO d'un GPIO port peuvent être configuré indépendaments en entrée ou en sortie.

### GPIO Intput mode : Pull Up and Pull Down


![Pull-Up-Pull-Down](SOFTWARE/GPIO/Pull-up-and-Pull-down-Resistor.png)

### GPIO Input : Schmitt Trigger

Habituellement chaques entrée d'un GPIO contiennent un trigger de Schmitt. Ce dernier utilise un comparateur pour convertir un signal soit bruité pour obtenir une sortie plus clean.

Le trigger de Schmitt utilise deux valeurs de seuil et évite ainsi les effets indésirables d'un simple comparateur.
![Schmitt](SOFTWARE/GPIO/Schmitt-Trigger.png)

### GPIO Open-Drain Output

![Open-Drain](https://www.elprocus.com/wp-content/uploads/op3.png)
