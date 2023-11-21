# Les mémoires non volatile 
## Implémentation basique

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

## Gestion des reset ou des pertes d'alimentations

Au fur et à mesure que nous remplissons la page Flash avec de nouvelles versions des objets de données, il ne reste finalement plus de place pour écrire de nouvelles données d'objet. À ce stade, nous vous devez effacer la page et recommencer en écrivant uniquement les dernières versions de chaque objet sur la page flash. Cependant, dans de nombreuses applications, des pannes de courant ou des réinitialisations peuvent survenir à tout moment, et nous ne devrions pas risquer de perdre des données si cela se produit. Si une réinitialisation se produit après le flash la page est effacée, mais avant que les objets de données ne soient réécrits, nous perdrons ces données. Pour gérer ce cas, nous introduisons une deuxième page, sur laquelle nous copions la dernière version des objets de données, avant d'effacer la page d'origine, comme le montre la figure suivante.
Ensuite, nous pouvons commencer à remplir la deuxième page avec des données. Lorsque la deuxième page est pleine, nous déplaçons les dernières données vers la première page et ainsi sur. Ce mécanisme, où le stockage est alterné entre deux pages flash, est le fonctionnement du PS Store.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/615d863d-75cf-4213-9ce1-d883ddfcd52b)


## References

https://www.silabs.com/documents/public/user-guides/ug103-07-non-volatile-data-storage-fundamentals.pdf

