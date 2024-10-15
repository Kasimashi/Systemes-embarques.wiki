# La puissance d'un signal radio

## Introduction

L’unité de base de la mesure RF est le watt. Un point d’accès peut être réglé à 30 mW (milliwatts) par exemple. D’autres unités de mesure sont le dB, dBi, dBd et dBm. Les unités de mesure qui sont utilisées pour mesurer l’amplitude émise et reçue sont des mesures de puissance absolues. Les unités de mesures relatives sont souvent utilisées pour établir le gain ou la perte lié à l’introduction d’un câble ou d’une antenne. Les mesures relatives sont aussi utilisées pour représenter la différence de puissance entre un point A et un point B. En d’autres termes, les unités relatives sont des mesures de changement de puissance.

| Puissance absolue | 	Puissance relative | 
|-----------------|-----------------|
| watt (W)	|  décibel (dB) | 
| milliwatt (mW)	|  décibels relatifs à une antenne isotrope (dBi) | 
| décibels relatifs à 1 milliwatt (dBm)	|  décibels relatifs à une antenne dipôle demi-onde (dBd)| 

 ### Le WATT (W)

Un watt (W) est l’unité principale de mesure de puissance, du nom de l’inventeur écossais du 18ème siècle James Watt.. La quantité de puissance émise par une borne est un exemple de mesure absolue de puissance. C’est la vraie mesure de puissance et non pas un ratio ou une valeur relative. En d’autres termes, c’est une quantité de puissance mesurable avec un instrument adapté comme un wattmètre. Une mesure de puissance maximum typique rencontrée dans le domaine du Wi-Fi correspond à 100 mW.

La mesure de puissance AC peut être calculée à l’aide de la formule :  
P = E × I
avec  P en tant que puissance en watt, E en tant que tension en volt et I en tant qu’intensité en ampère. Un watt est égal à un ampère (amp) de courant circulant à un volt.

### Le MILIWATT (mW)

Un milliwatt correspond à 1/1000 de watt. L’intérêt de cette unité de mesure est que la majorité des équipements 802.11 d’intérieur transmettent à des niveaux de puissance compris entre 1 mW et 100 mW. Il faut prendre en compte le fait que les câbles vont atténuer le signal et que l’antenne va l’amplifier. Bien que les organismes de régulation, tels que le FCC, peuvent permettre une puissance en sortie, « Intentional Radiator » (IR), allant jusqu’à 1 watt, seuls quelques rares cas d’utilisation de ponts en point-à-point, nous amènent à utiliser des équipements 802.11 avec plus de 300 mW de puissance de transmission.

Tous les constructeurs ne représentent pas les puissances de transmission de la même manière. les réglages de puissance de transmission de la majorité des constructeurs représente l’IR, alors que que les valeurs d’autres constructeurs représentent l’EIRP. Certains mettront les valeurs en mW alors que d’autres utiliseront le dBm ou même un pourcentage.

### Le DECIBEL (dB)

Le décibel est une unité de comparaison et non une unité de mesure. Par conséquent, il est utilisé pour représenter une différence entre deux valeurs. Le décibel est une expression relative et une mesure de changement de puissance. Dans les réseaux sans fil, les décibels sont souvent utilisés, soit pour comparer la puissance de deux émetteurs, soit plus généralement, pour comparer la différence ou perte entre l’EIRP à la sortie de l’antenne émettrice et la quantité de puissance reçue par l’antenne du récepteur.

Le décibel est dérivé du terme bel. Les employés de « Bell Telephone Laboratories » avaient besoin d’une manière de représenter les pertes de puissances, en tant que ratios de puissances, sur les lignes téléphoniques. Ils ont défini le bel comme un ratio de 10 pour 1 entre la puissance de deux sons. Prenons par exemple un point d’accès qui transmet à 100 mW. Le portable1 reçoit le signal de la borne à un niveau de puissance de 10 mW et le portable2 reçoit le signal de la borne à un niveau de puissance de 1 mW. La différence entre le signal de la borne (100 mW) et le portable1 (10 mW) est de 100:10, soit un ratio de 10:1 ou 1 bel. La différence entre le signal du portable1 (10 mW) et du portable2 (1 mW) est aussi un ratio de 10:1, soit 1 bel. Donc la différence de puissance entre le point d’accès et portable2 est de 2 bels.

Les bels peuvent être étudiés sous un angle mathématique à l’aide des logarithmes. Appelons  $P_{AP}$ la puissance du point d’accès et  $P_{P2}$ la puissance du portable2. La formule est$y=log(P_{AP}/P_{P2})$, soit $y=log(100/1)$ ou $y=log(100)$. La question devient : à quelle puissance doit on élever 10 pour obtenir 100 ? La réponse est 2 bels car  $10^2=100$.

Dans certains environnements les bels ne sont pas assez précis et c’est pour cela que l’on utilise les décibels à la place. Un décibel est égal à  
1/10 de bel, donc pour calculer les décibels il faut multiplier les bels par 10.

$bels=log(P1/P2)$
 
$décibels=10×log(P1/P2)$
 
En reprenant l’exemple précédant afin de calculer en décibels, la formule devient :  
$y=10×log(100/1)$  ou  $y=10×log(100)$ , c’est à dire +20 décibels ou +2 bels.

Il est possible de travailler avec les milliwatts, mais dans la mesure où les changement de puissances se calculent avec des formules logarithmiques, les différences entre les valeurs peuvent devenir très grandes et difficiles à manipuler. Il est plus simple de dire qu’un signal de 100 mW décroit de 70 dB plutôt que de dire qu’il s’est atténué à 0,00001 mW. C’est pour cette raison que la formule de « Free Space Path Loss » (FSPL) est donnée sous forme logarithmique.

### Le DECIBEL ISOTROPE (dBi)

De manière théorique, une antenne isotrope peut diffuser un signal équivalent dans toutes les directions. Il est impossible de construire une antenne capable de faire ça. Dans certains cas, on ne souhaite pas diffuser dans toutes les directions parce qu’on préfère concentrer le signal de l’antenne dans une direction particulière. Le gain de puissance d’une antenne comparé à ce qu’une antenne isotrope générerait s’appelle « Decibels Isotropic » (dBi) ou gain en décibel par rapport à une antenne isotrope ou changement de puissance par rapport à une antenne. Du fait que les antennes sont mesurées en gain et non pas en puissance, on peut en conclure que le dBi est une mesure relative et non une mesure absolue. le dBi est le gain de l’antenne mesuré au point le plus fort ou point de concentration du signal de l’antenne. Dans la mesure où les antennes concentrent toujours leur énergie plus dans une direction qu’une autre, la valeur dBi d’une antenne est toujours un gain positif et non une perte. Il existe, tout de même, des antennes avec des valeur dBi à 0, qui sont appelées des antennes « No-gain » ou « Unity-gain ».

L’antenne dipôle « Half -wave » est un type d’antenne classique utilisée sur les points d’accès. C’est une petite antenne omnidirectionnelle, d’usage général, recouverte de caoutchouc. Une antenne dipôle demi-onde 2,4 GHz possède une valeur dBi de 2,14.

### Le DECIBEL DIPOLE (dBd)

Si la puissance en entrée d’une antenne est de 100 mW et que la puissance à la sortie est de 200 mW, le gain de l’antenne est de 3 décibel istrope (dBi). Le gain de certaines antennes peut être mesuré en décibel dipôle (dBd) ou gain en décibel par rapport à une antenne dipôle. Une antenne dipôle est omnidirectionnelle. L’unité dBd est est une mesure relative et non une mesure de puissante. Une antenne dipôle standard a une valeur dBi de 2,14. Si une antenne a une valeur de 3 dBd, cela signifie qu’elle est 3 dB supérieure a une antenne dipôle. Dans la mesure où une antenne dipôle a une valeur de 2,24 dBi, il suffit d’ajouter 3 à 2,14 pour déterminer que cette antenne est équivalente à une antenne de 5,14 dBi.

$0dBd=2,14dBi$

$dBi=dBd+2,14$

$dBd=dBi−2,14$

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/a1a61ed5-41f7-4909-ba49-1dce6d487bd3)

### Le DECIBEL MILLIWATT (dBm)

La mesure de l’énergie RF en mW n’est pas toujours adéquate pour travailler avec des petites valeurs. Le dBm (« db »-milliwatts) est la comparaison du niveau de puissance comparé à un milliwatt (0 dBm = 1 mW et +20 dBm = 100 mW). Du fait que le dBm est une mesure relative (dB) qui est comparée à une valeur absolue connue (1 mW), c’est une mesure absolue et logarithmique de puissance du signal. Étant donné que dans le monde du Wi-Fi, les valeurs de puissance manipulées sont très faibles (< 1 mW), les valeurs en milliwatts sont converties en logarithme de base 10. Comme les valeurs obtenues en logarithmes sont assez faibles, alors la convention multiplie cette valeur par 10 pour obtenir une unité appelée dBm.

$P_{dBm} = 10 \times log(P_{mW})$
et
$P_{mW} = 10^{P_{dBm}/10}$

dBm | mW | dBm | mW
-- | -- | -- | --
0 dBm | 1 mW | 0 dBm | 1 mW
1 dBm | 1,25 mW | -1 dBm | 0,8 mW
3 dBm | 2 mW | -3 dBm | 0,5 mW
6 dBm | 4 mW | -6 dBm | 0,25 mW
7 dBm | 5 mW | -7 dBm | 0,20 mW
10 dBm | 10 mW | -10 dBm | 0,10 mW
12 dBm | 16 mW | -12 dBm | 0,06 mW
13 dBm | 20 mW | -13 dBm | 0,05 mW
15 dBm | 32 mW | -15 dBm | 0,03 mW
17 dBm | 50 mW | -17 dBm | 0,02 mW
20 dBm | 100 mW | -20 dBm | 0,01 mW
30 dBm | 1000 mW (1 W) | -30 dBm | 0,001 mW
40 dBm | 10.000 mW (10 W) | -40 dBm | 0,0001 mW

On observe, dans le tableau ci-dessus que :

- 0 dBm équivaut à 1 mW
- une augmentation de 3 dB correspond au doublement (2x) de la puissance
- une augmentation de 6 dB équivaut au quadruplement (4x) de la puissance
- une augmentation de 10 dB équivaut à multiplier la puissance par 10
- une baisse de 3 dB implique une réduction de moitié ( $1/2 * x$) de la puissance
- une baisse de 6 dB correspond à une réduction du quart ( $1/4 * x$) de la puissance
- une baisse de 10 dB équivaut diviser la puissance par 10

Augmentation | Coefficient | Réduction | Coefficient
-- | -- | -- | --
0 dB | 1 x | 0 dB | 1 x
1 dB | 1,25 x | -1 dB | 0,8 x
3 dB | 2 x | -3 dB | 0,5 x
6 dB | 4 x | -6 dB | 0,25 x
10 dB | 10 x | -10 dB | 0,10 x
12 dB | 16 x | -12 dB | 0,06 x
20 dB | 100 x | -20 dB | 0,01 x
30 dB | 1.000 x | -30 dB | 0,001 x
40 dB | 10.000 x | -40 dB | 0,0001 x

![image](https://github.com/user-attachments/assets/c4880665-f672-46be-91ea-503abbdf6bf2)

## Astuce de calcul

Il est possible de manipuler les mathématiques RF sans utiliser les logarithmes, afin de trouver des valeurs approchées. Nous connaissons déjà la règle des 6 dB, qui indique que pour doubler la distance utile, la puissance du signal doit être augmentée de 6 dB, ce qui revient à multiplier la puissance absolue émise par 4 (2 x 3 dB).

La règle des 10 et des 3 comporte quatre composantes à retenir :

- Pour chaque gain de 3 dB (relatif), on double la puissance absolue (mW)
- Pour chaque perte de 3 dB (relatif), on divise par deux la puissance absolue (mW)
- Pour chaque gain de 10 dB (relatif), on multiplie par 10 la puissance absolue (mW)
- Pour chaque perte de 10 dB (relatif), on divise par 10 la puissance absolue (mW)
Par exemple, si le point d’accès est configuré pour émettre à 100 mW est que l’antenne fournit un gain passif de 3 dBi, alors la quantité d’énergie diffusée par l’antenne (EIRP) est de 200 mW. Si le point d’accès est connecté à un câble qui introduit une perte de 3 dB, alors le niveau d’amplitude absolue à la sortie du câble est de 50 mW.

Il faut garder à l’esprit que le dBm est une unité de puissance et que le dB est une unité de changement qui peut être appliquée à dBm. Si on part d’un signal de +10 dBm et que l’on applique une augmentation de 3 dB, on ajoute ces deux nombres pour obtenir un signal de + 13 dBm.


| 3 | + | dBm | mW | x | 2 |
| -- | -- | -- | -- | -- | -- |
| + | 3 | 3 | 2 | x | 2 |
| + | 3 | 6 | 4 | x | 2 |
| + | 10 | 16 | 40 | x | 10 |
| + | 10 | 26 | 400 | x | 10 |
| – | 3 | 23 | 200 | ÷ | 2 |
| – | 3 | 20 | 100 | ÷ | 2 |

