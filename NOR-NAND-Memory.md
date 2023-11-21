# Les mémoires Flash/NVM
Il existe deux types de [mémoire flash](https://recoverit.wondershare.com/flashdrive-recovery/what-is-flash-memory.html). Mémoire flash de type NOR et mémoire flash de type NAND. Une mémoire Flash est composée de FGMOS ou FGMOSFETs (Floating Gate Metal Oxide Field Effect Transistors). Chaque FGMOS est un composant électronique qui peut stocker soit 0 soit 1. C'est pourquoi ces transistors sont appelés cellules.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/1e90e172-a8a1-42af-8819-2b0ee30bd287)

Un transistor à grille flottante ou MOSFET à grille flottante (FGMOS) est similaire à un MOSFET classique, sauf qu'il possède une grille flottante supplémentaire isolée électriquement entre la grille et le canal.
Étant donné que la grille flottante est électriquement isolée, tout électron atteignant la grille y sera piégé même après la suppression de la tension. Cela fournit la propriété non volatile de la mémoire. Contrairement à un MOSFET classique, qui a une tension de seuil fixe, la tension de seuil d'un FGMOS dépendra de la quantité de charge stockée dans la grille flottante. Plus il y a de charge, plus la tension de seuil est élevée. Semblable à un MOSFET ordinaire, lorsque la tension appliquée à la grille de contrôle est supérieure à la tension de seuil, le FGMOS commence à conduire. Les informations stockées dans le FGMOS sont ainsi identifiées en mesurant sa tension de seuil et en la comparant à un niveau de tension fixe. C'est ce qu'on appelle une opération de lecture dans la mémoire Flash.

https://www.embedded.com/flash-101-types-of-nand-flash/

## La mémoire NAND

La mémoire flash NAND a été développée par une société japonaise bien connue, Toshiba, en 1989. Fujio Masuoka était l'ingénieur principal qui a créé ce type de mémoire flash avec ses coéquipiers déterminés. Les inventions de Fujio Masuoka ont changé le monde à jamais, car son objectif était de remplacer les dispositifs de stockage magnétique, gros, lourds, anciens et lents. La mémoire NAND Flash est aujourd'hui installée dans la plupart des appareils numériques.

Dans la mémoire flash NAND, ces cellules sont disposées en série, c'est pourquoi nous ne pouvons accéder à cette mémoire que de manière sérielle. La mémoire flash NAND est non volatile par nature. Cela signifie qu'il peut stocker en permanence son contenu même lorsqu'il n'est pas connecté à une source d'alimentation.
La mémoire NAND Flash comporte des millions de cellules de mémoire à piège à charge qui sont constituées de MOSFETs. Ces cellules sont créées à l'aide de la technologie nanométrique. Chaque cellule de mémoire flash à piège de charge (CTF) peut soit piéger des électrons, soit les libérer. Ainsi, chaque cellule ne pouvait représenter qu'un seul bit, soit 0 ou 1, dans le passé.

## La mémoire NOR

Ces cellules sont empilées en parallèle dans la Mémoire Flash NOR. Par conséquent, nous pouvons lire le contenu de cette mémoire relativement rapidement. La Mémoire Flash NOR est également non volatile, ce qui signifie qu'elle peut stocker son contenu même lorsqu'elle n'est pas reliée à une source d'alimentation, telle qu'une batterie ou un bloc d'alimentation. Dans la mémoire NOR, ce sont des octets individuels qui sont adressés au lieu d'une page entière.

Cette forme de mémoire est utilisée dans les situations suivantes :

- Mémoire vive statique (SRAM)
- Instruments Scientifiques
- Dispositifs médicaux
- Téléphones Portables
- Autres appareils mobiles
- Appareils avec méthode d'exécution sur place

### Comment cela fonctionne ?

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/bdf74243-7dce-43f9-87d6-7b336744e48d)

Les transistors à effet de champ [FGMOS](https://en.wikipedia.org/wiki/Floating-gate_MOSFET)(Floating Gate Metal Oxide Semiconductor Field Effect Transistors) sont les éléments fondamentaux de la mémoire Flash NOR. Chaque transistor contient une zone de porte flottante. Cette zone a la capacité de piéger ou de libérer des électrons. En allumant le transistor, ces électrons sont piégés. Comme chaque transistor peut représenter 0 ou 1, on parle de cellule de mémoire.

#### Serial NOR
La Serial NOR Flash est également connue sous le nom de SPI NOR, qui signifie " Serial Peripheral Interface ". Elle comporte des secteurs et des pages, les secteurs étant plus grands que les pages. Un secteur est un morceau de mémoire dont tout le contenu peut être effacé en une seule fois pendant que les données sont écrites sur les pages.

#### Parallel NOR
Dans ce type de Flash NOR, le contrôleur de mémoire adresse la mémoire par l'intermédiaire d'un bus d'adresse parallèle. Le parallel NOR peut avoir un bus de 8 ou 16 bits. Un bus d'adresse de 16 bits peut accéder à la mémoire parallel NOR, qui dispose d'une capacité de stockage supplémentaire.

#### Les fabriquants principaux

Les fabricants de mémoires flash NOR, y compris le principal fabricant des États-Unis, ont connu des circonstances importantes en 2016. Cependant, de nombreuses entreprises américaines de premier plan continuent de fabriquer des mémoires flash NOR de haute qualité. Selon une enquête de 2016, les principaux fabricants de mémoire Flash NOR sont les suivants :

- Cypress Semiconductor Corp
- Macronix International Co. Ltd.
- GigaDevice Semiconductor
- Winbond Electronics Corp.
- Micron Technology Inc.

## Implémentation Software
### Implémentation basique

L'une des caractéristiques de la mémoire flash est qu'elle est inscriptible en morceaux plus petits, généralement des mots de 32 bits, alors qu'elle ne peut être effacée qu'en plusieurs fois. Des morceaux plus gros, généralement des pages de plusieurs kilo-octets. Lors de l'utilisation de Flash comme stockage de données, l'option de mise en œuvre la plus simple serait de stocker chaque objet de données dans sa propre page flash, comme le montre la figure suivante. De cette façon, chaque objet peut être effacé et réécrit sans influencer les autres objets de données. Habituellement, les objets de données sont beaucoup plus petits que la taille de la page, et cette solution n'est pas un moyen efficace d’utiliser l’espace flash disponible.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/fbf385be-4d1b-407a-a3e9-8bb0081ff2eb)

Pour éviter de gaspiller de l'espace flash, nous pouvons stocker plusieurs objets de données sur une seule page flash, comme le montre la figure suivante. Cette solution alors introduit un défi lorsque nous voulons écrire une nouvelle valeur dans l'un des objets de données. Dans ce cas, la page doit être effacée avant tout les objets sont réécrits sur la page, y compris l'objet que nous avons modifié. Comme la mémoire flash ne peut supporter qu'une quantité limitée de flash s'efface avant que les cellules flash ne soient usées, cette solution entraîne une durée de vie très limitée de l'appareil.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/92a7cd56-e6fc-4a91-b5d7-722688b2a0af)

Pour éviter d'effacer la page flash à chaque écriture d'objet, nous pouvons écrire de nouvelles versions de chaque objet dans de nouveaux emplacements vides du fichier.
page flash. Il s'agit d'une forme simple de nivellement de l'usure qui réduit le nombre d'effacements de pages. Cependant, cela nécessite que nous stockions une partie
des informations d'identification ainsi que les données de l'objet qui nous indiquent à quel objet appartiennent les données, afin que nous sachions comment trouver la dernière version de l'objet de données. Ceci est illustré dans la figure suivante, où une clé est ajoutée à chaque version des données d'objet pour identifier ce qui
objet auquel appartiennent les données. Lors de l'accès à un objet, nous devons ensuite rechercher dans la page flash la version la plus récente du
objet. Dans ce cas, la version la plus récente est celle avec l'adresse la plus élevée, car nous commençons à écrire à partir de l'adresse la plus basse de la page.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/ad0bd1f3-9f46-44a7-addc-a8f5c45f683f)

### Gestion des reset ou des pertes d'alimentations

Au fur et à mesure que nous remplissons la page Flash avec de nouvelles versions des objets de données, il ne reste finalement plus de place pour écrire de nouvelles données d'objet. À ce stade, nous vous devez effacer la page et recommencer en écrivant uniquement les dernières versions de chaque objet sur la page flash. Cependant, dans de nombreuses applications, des pannes de courant ou des réinitialisations peuvent survenir à tout moment, et nous ne devrions pas risquer de perdre des données si cela se produit. Si une réinitialisation se produit après le flash la page est effacée, mais avant que les objets de données ne soient réécrits, nous perdrons ces données. Pour gérer ce cas, nous introduisons une deuxième page, sur laquelle nous copions la dernière version des objets de données, avant d'effacer la page d'origine, comme le montre la figure suivante.
Ensuite, nous pouvons commencer à remplir la deuxième page avec des données. Lorsque la deuxième page est pleine, nous déplaçons les dernières données vers la première page et ainsi sur. Ce mécanisme, où le stockage est alterné entre deux pages flash, est le fonctionnement du PS Store.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/615d863d-75cf-4213-9ce1-d883ddfcd52b)


### References

https://www.silabs.com/documents/public/user-guides/ug103-07-non-volatile-data-storage-fundamentals.pdf

