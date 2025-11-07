# Les condensateurs

Le rôle d'un condensateur est de stocker l'énergie, ce qui le différencie d'une batterie est sa capacité à se **se charger et se décharger** beaucoup plus rapidement. La formule mathématique qui caractérise un condensateur est la suivante : 

| Equation caractéristique  | Impédance |
| :--------------- |:---------------:|
| $i= C \times \dfrac{dU}{dt}$  |   $Z= \frac{U}{i} = \frac{1}{jC\omega}$        |


Il est utilisé pour : 
- Atténuer les interruptions de l'alimentations.
- Le filtrage (Filtre passe bas, passe haut etc ...)

Il est caractérisé par : 
- Sa capacité en Farad (Plus généralement en uF)
- Sa tension maximale de fonctionnement (souvent inscrite sur ce dernier) --> Si dépassement de cette valeur il peut "exploser"

Pour cela on peut imaginer un réservoir qui se charge ou se décharge en fonction d'un débit entrant / sortant: 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/132ec528-082b-4592-a57e-dd78c0ea352d)

## Marquage

<img width="417" height="257" alt="image" src="https://github.com/user-attachments/assets/26831674-1e37-4009-bb2e-e66741634e00" />


## Le condensateur céramique

Le condensateur est un dispositif électronique qui stocke l'énergie dans un champ électrique interne. C'est un composant électronique passif de base.

Tous les condensateurs sont constitués de la même structure de base, à savoir deux plaques conductrices séparées par un isolant, appelé diélectrique, qui peut être polarisé par l'application d'un champ électrique.
La capacité est proportionnelle à la surface de la plaque, A, et inversement proportionnelle à la distance entre les plaques, d.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/dfdbb084-e95a-42a8-adc2-889583e958dc)

La capacité du condensateur plan de base peut être calculée à l'aide de l'Équation : 

$C = \epsilon \times A/d$

- C est la capacité en Farads
- A est la surface de la plaque en mètres carrés
- d est la distance entre les plaques en mètres
- ε est la permittivité du matériau diélectrique : ε est égal à la permittivité relative du diélectrique, εr, multipliée par la permittivité du vide, ε0. La permittivité relative, εr, est souvent appelée constante diélectrique, k.

## Le condensateur électrolytique 

Un condensateur électrolytique est fabriqué en ayant un liquide ionique comme l'une des plaques conductrices du condensateur. 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/1350910d-a689-4859-9d45-46baf02f87bb)

La plupart des condensateurs électrolytiques sont polarisés. Cela signifie que la tension à l'anode ne peut pas devenir négative par rapport à la tension appliquée à la cathode. Si cela se produit, le condensateur est corrompu par échange d'ions. Les condensateurs électrolytiques sont réputés pour leur efficacité volumétrique plus élevée. Cela signifie qu'un petit condensateur **est capable de contenir une plus grande quantité de charges qu'un condensateur céramique** de la même taille.

