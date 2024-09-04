# Le Quartz

C'est un composant électronique qui permet de cadencer un système à une fréquence donnée.
Son apparence et son symbole électrique est représenté dans la figure ci-dessous.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/a967bbb5-c8ba-4238-b4a2-12b9506f545a)

C'est une pierre qui lorsqu'elle est frappée créer de l'électricité. (brièvement).
C'est d'ailleurs ce qui est utilisé dans les briquets piézoélectrique.
Un marteau monté sur ressort, vient frapper rapidement un quartz qui créer brie vêlement un arc électrique qui permet d'enflammer le gaz.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/bd7368a7-4671-4123-b6b2-348da165abac)

Ce phénomène existe aussi dans l'autre sens : si on injecte de l'électricité dans le quartz il se contracte et oscille à une fréquence donnée. 
On peux alors grâce au microcontrôleur compter le nombre d'oscillation et déterminer une échelle de temps. 
Il est possible alors d'utiliser ce compteur comme une horloge ou pour cadencer le microprocesseur.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/9224d992-1113-47d5-a9a8-448eda46e8cb)

## Oscillateur TCXO

Dans certaines circonstances, généralement des conceptions de petit format avec une dissipation thermique réduite ou des environnements avec des variations de température extrêmes, il peut être nécessaire d'utiliser un TCXO (Temperature Compensated Crystal Oscillator) pour obtenir une meilleure précision.
