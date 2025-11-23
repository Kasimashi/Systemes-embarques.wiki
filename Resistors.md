# Les résistances

Les résistances sont des composants électroniques qui permettent de réduire le courant (réduit l'énergie du circuit sous forme de chaleur) pour protéger les circuits sans elle les produits serait détruit, elle répond à la loi d'Ohm,  elle ressemble physiquement à ceci : et leurs symboles sont représenté par le schéma-ci dessous peuvent être de différent type, rhéostat, thermistance etc ...
La résistance est une mesure de la facilité avec laquelle les électrons peuvent circuler dans un matériau.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/bcb23a3f-cce0-493d-9a8d-4782b42afeea)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/ca8aeeda-8c01-4e2a-b67e-988ea81586dd)

Toutes les résistances ont 3 caractéristiques très importantes : 
- Une résistance nominale : 50 ohm (+- 5% : tolérance)
- Une Tension Nominale (350V)
- Une Puissance Nominale 0.5 Watts : se calcul avec la formule : $P=Ri^{2}$ avec $i=U/R$, **si on dépasse cette valeur la résistance sera détruite**.

Exemple de puissance nominale suivant le type de résistance : 

Type | Power Rating | Stability
-- | -- | --
Metal Film | Very low at less than 3 Watts | High 1%
Carbon | Low at less than 5 Watts | Low 20%
Wirewound | High up to 500 Watts | High 1%


Plus la résistance est grande : Plus la chaleur sera dissipe sur la surface et pourra donc supporter de grosse température : donc la puissance nominale sera élevé 

## Comment ça marche ?

Les résistances rendent le flux d'électron plus difficile , ces collisions convertissent l'énergie cinétique des électrons en chaleur.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/57236289-917a-4e08-887f-e88aae0ff40f)

En réalité elles sont composés d'un noyau en céramique et une pellicule de carbone, reliés par deux connecteurs métallique : Pour contrôler la valeur de la résistance une rainure hélicoïdale est coupée dans la couche de carbone/métal. 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/1abcaecf-da36-4921-80ea-cb43621f1e82)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/891323ec-20a2-43db-abc1-d02ee3578733)

Pour les résistances CMS le principe est plutôt simple , on vient découper à l'aide d'un laser la partie résistive pour augmenter la résistance du composant: **A noter que la puissance nominale de ces résistances sont très faible**

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/d90f9f9a-0e7e-4e9f-a7aa-252157c0ccd3)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/d9e763ac-3c30-4d08-90b9-04ab7938bab9)

## Les résistances "classique"

Elles ont une valeur de résistance fixe , et les bandes colorés sur ces dernières indique leur valeur. 
Elle peuvent être traversante ou montée en surface. 
Sur les résistances montée en surface les deux/trois premiers chiffres correspondent à la valeur (valeur significative) et le dernier chiffre au multiplicateur.
Quand le R apparait : il correspond au "." décimal par exemple R56=0.56ohm 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/58602e2c-0ac2-45d6-b2c0-0e456ebecf67)

### Marquage CMS : E24 / E96, EIA-96 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/035afb30-a72f-45d8-a67f-59900f1e3357)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/f1b0e000-3fc6-4a77-80a8-752880a594ea)