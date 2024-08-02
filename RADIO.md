# Ondes radios

## Propagation

Il est nécessaire d'avoir une culture minimum sur la propagation des ondes hertziennes afin de pouvoir mettre en place une architecture réseau sans fil, et notamment de disposer les bornes d'accès (point d'accès) de telle façon à obtenir une portée optimale.

Les ondes radio (notées RF pour Radio Frequency) se propagent en ligne droite dans plusieurs directions. La vitesse de propagation des ondes dans le vide est de 3.108 m/s.

Dans tout autre milieu, le signal subit un affaiblissement dû à

- La réflexion
- La réfraction
- La diffraction
- L'absorption

## Absorption

Lorsqu'une onde radio rencontre un obstacle, une partie de son énergie est absorbée et transformée en énergie, une partie continue à se propager de façon atténuée et une partie peut éventuellement être réfléchie.

On appelle atténuation d'un signal la réduction de la puissance de celui-ci lors d'une transmission. L'atténuation est mesurée en bels (dont le symbole est B) et est égale au logarithme en base 10 de la puissance à la sortie du support de transmission, divisée par la puissance à l'entrée. On préfère généralement utiliser le décibel (dont le symbole est dB) correspondant à un dixième de la valeur en Bels. Ainsi un Bel représentant 10 décibels la formule devient :

$R (dB) = (10) * log (P2/P1)$

Lorsque R est positif on parle d'amplification, lorsqu'il est négatif on parle d'atténuation. Dans le cas des transmissions sans fil il s'agit plus particulièrement d'atténuations.

![image](https://user-images.githubusercontent.com/62567511/219863953-71e3145f-0e3e-49bb-bff0-bde3f3f8c826.png)

L'atténuation augmente avec l'augmentation de la fréquence ou de la distance. De plus lors de la collision avec un obstacle, la valeur de l'atténuation dépend fortement du matériau composant l'obstacle. Généralement les obstacles métalliques provoquent une forte réflexion, tandis que l'eau absorbe le signal.

## Réflexion

Lorsqu'une onde radio rencontre un obstacle, tout ou partie de l'onde est réfléchie, avec une perte de puissance. La réflexion est telle que l'angle d'incidence est égal à l'angle de réflexion.

![image](https://user-images.githubusercontent.com/62567511/219863978-70ad5c5a-0ab8-4fe0-96dd-eab4e0099571.png)

Par définition une onde radio est susceptible de se propager dans plusieurs directions. Par réflexions successives un signal source peut être amené à atteindre une station ou un point d'accès en empruntant des chemins multiples (on parle de multipath ou en français cheminements multiples).

![image](https://user-images.githubusercontent.com/62567511/219863994-0b5b3a08-4a20-44dc-90f5-7f710ed9f06a.png)

La différence de temps de propagation (appelées délai de propagation) entre deux signaux ayant emprunté des chemins différents peut provoquer des interférences au niveau du récepteur car les données reçues se chevauchent.

Ces interférences deviennent de plus en plus importantes lorsque la vitesse de transmission augmente car les intervalles de temps entre les données sont de plus en plus courts. Les chemins de propagations multiples limitent ainsi la vitesse de transmission dans les réseaux sans fil.

Pour remédier à ce problème les cartes Wi-Fi et points d'accès embarquent deux antennes par émetteur. Ainsi, grâce à l'action de l'AGC (Aquisition Gain Controller), qui commute immédiatement d'une antenne à l'autre suivant la puissance des signaux, le point d'accès est capable de distinguer deux signaux provenant de la même station. Les signaux reçus par ces deux antennes sont dit décorrélés (indépendants) si ils sont séparés de Lambda/2 (6,25 cm à 2.4GHz).

## Propriété des milieux

L'affaiblissement de la puissance du signal est en grande partie du aux propriétés des milieux traversés par l'onde. Voici un tableau donnant les niveaux d'atténuation pour différents matériaux :

Matériaux | Affaiblissement | Exemples
-- | -- | --
Air | Aucun | Espace ouvert, cour intérieure
Bois | Faible | Porte, plancher, cloison
Plastique | Faible | Cloison
Verre | Faible | Vitres non teintées
Verre teinté | Moyen | Vitres teintées
Eau | Moyen | Aquarium, fontaine
Etres vivants | Moyen | Foule, animaux, humains, végétation
Briques | Moyen | Murs
Plâtre | Moyen | Cloisons
Céramique | Elevé | Carrelage
Papier | Elevé | Rouleaux de papier
Béton | Elevé | Murs porteurs, étages, piliers
Verre blindé | Elevé | Vitres pare-balles
Métal | Très élevé | Béton armé, miroirs, armoire métallique, cage d'ascenseur

## Chambre Anéchoïque

![image](https://github.com/user-attachments/assets/3a068fff-d2bd-4ba5-b15a-8370f4bf6751)

Une chambre anéchoïque : Croyez moi, ce n’est pas une chambre ou vous aimeriez dormir. Une chambre anéchoïque, ou chambre sourde, est une pièce, recouverte d’un matériau qui absorbe les ondes sonores au maximum. En effet, cette pièce absorbe 99.9% du son ! Autant vous dire qu’on est proche du silence total
Comment ça marche ? Grâce a mon magnifique schéma vous devriez comprendre

![image](https://github.com/user-attachments/assets/8f65a0de-e558-40b0-8447-f467b90095c4)

Sur certain points, le son se comporte comme la lumière et peut donc être réfléchi. C’est que qu’il se passe dans cette pièce : la chambre est recouverte d’un matériau super isolant disposé en forme de cônes, parfois horizontalement, parfois verticalement. Lorsque le son pénètre un cône, une partie est absorbée, une autre est réfléchie vers l’intérieur du cône et ainsi de suite. La forme des cônes fait que le son n’en ressort presque pas.

**A quoi ça sert ?**

On peut se le demander. La première utilisation, c’est la mesure : cette chambre permet de mesurer le niveau d’intensité sonore de certains appareils devant correspondre à une norme (télé, téléphone, etc…) et offre une mesure très, très précise car privée de toute réverbération ou parasite. Cette précision permet d’aborder la mesure de nouveaux sons, presque inaudibles pour nous car trop faibles, mais audibles pour certain animaux par exemple.

Enfin, et c’est l’aspect le plus intéressant : la chambre sert à étudier le comportement humain dans un lieu silencieux et plongé dans l’obscurité. En effet il est dit que vous ne pouvez pas rester plus de 45 minutes dans cette chambre ! Pourquoi ? Cette pièce rend littéralement fou, car comme le son ne sort pas des cônes, cela veut dire que même si vous criez dans cette pièce, le son ne vous revient pas et vous ne vous entendrez pas crier ! 

On en renvient a mon titre "le bruit, c’est vous". Dans cette pièce où règne le silence, si vous êtes incapables de vous entendre parler, vous entendez la circulation de votre sang, les battements de votre cœur et l’air qui passe dans vos poumons. Ainsi, dans cette chambre, au-delà de 30 minutes vous devrez vous asseoir car vous perdrez l’équilibre, et au bout de 45 minutes, vous devrez sortir, car vous serez en proie aux bruits de votre propre corps et à des hallucinations.

A noter que Steven Orfield, propriétaire d’un petit paradis de silence, capable de tenir personnellement 30 minutes dans la pièce, ne manque jamais d’inviter les journalistes à y entrer pour établir un record, record qui est de 45 minutes pour un de ces journalistes.

Voila pour ce qui est de notre chambre anéchoïque. Bon d’accord, il n’y avait rien de très scientifique là dedans, mais l’enjeu est bien scientifique et le phénomène reste toujours impressionnant.







