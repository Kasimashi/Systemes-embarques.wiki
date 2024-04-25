# Facteur de puissance $\lambda$
Il est toujours compris entre 0 et 1.
Le facteur de puissance λ est le rapport de la puissance active P (kW) à la puissance apparente S (kVA)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/364880f7-025e-495c-8358-a825834edbb7)

En particulier, si le courant et la tension sont des fonctions sinusoïdales du temps, le facteur de puissance est égal au cosinus du déphasage entre le courant et la tension :

$\lambda = cos \phi$

## Puissance Active, Puissance Réactive, Puissance Apparente. 

Lorsqu'on met une charge (dipôle) dans un circuit se créer un déphasage entre i(t) et u(t).
Seulement dans le cas ou le circuit comporte des condensateurs (effet capacitif) ou des bobines (effet inductif).

Exemple : un moteur contient des bobines il y aura un décalage dans la tension / courant.

![image-8](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/798f1460-1e2e-4aa4-b777-4e2f88dd48ef)

- S = puissance apparente (VA), s'exprime en Volt-Ampère : celle donnée par le compteur Linky par exemple
- P = puissance active (W) en Watt : la puissance absorbé par le dipôle.
- Q = puissance réactive (VAR) en Volt-Ampère-Réactif : puissance utilisé par un dipôle inductif (non utile au travail d'un moteur : la mousse au dessus de la bière) , on peut adapter cette puissance par le rajout de condensateur (batterie de condensateurs).  On dit que les condensateurs "produise" de la puissance réactive. 
Produit principalement par des moteurs, matériel de froid, composants informatiques (Du matériel à effet inductif), surtout présente chez les industriels. 
- $\Phi$ est le facteur de puissance c'est le déphasage entre la tension et l'intensité.

Ref: https://www.youtube.com/watch?v=_TUdv30LSGU

## Analogie

Une comparaison mécanique possible serait le facteur d'embrayage d'une boîte de vitesses :

- lorsque la pédale d'embrayage est enfoncée, le moteur tourne (le courant circule) mais ne transmet aucune puissance au véhicule ; le facteur de puissance est nul,
- lorsque la pédale d'embrayage est relevée, le moteur tourne et toute sa puissance est transmise au véhicule pour son déplacement; le facteur de puissance est unitaire,
- lorsque l'on fait patiner l'embrayage, on est dans une situation intermédiaire, cela correspond au cas où le facteur de puissance est compris entre 0 et 1.