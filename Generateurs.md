# Les générateurs

## Association des générateurs

### Mise en série

https://www.tecnipass.com/videos/alimentations-cc-en-serie.mp4

Si chaque tension unitaire est sans risque (exemple : 12 Vcc), leur addition peut atteindre des seuils à risque : 10 accumulateurs de 12 V en série = 120 V

Ex : Les onduleurs de puissance utilisent un bus 240 Vcc avec 20 batteries 12 V en série !

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/fb277f9f-da84-482e-b77a-3d95ff612874)


### Mise en parallèle

https://www.tecnipass.com/videos/alimentations-cc-en-parallele.mp4

⚠️ Attention toutes les alimentations en pratique ne donne pas la même tension : c'est le générateur de plus forte tension qui va commencer à débiter du courant en premier, puis le second, le troisième etc ...

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/b643586a-2a39-4793-8935-82dd98231b0a)

Les seuls cas où c'est permis, et encore c'est risqué, c'est la mise en parallèle de piles ou de batteries, rigoureusement identiques, du même lot de fabrication et du même vécu. Cela permet de demander au couple de fournir un courant théoriquement double. C'est comme Ben Hur qui avait trois ou quatre chevaux, côte à côte devant son char.


Imagine son attelage avec un pur sang, une bourrique, un poney et un bœuf.

Si les tensions ne sont pas identiques (à ≃ ± 2%), la source la plus faible deviendra récepteur de l'autre avec un échauffement pouvant aller jusqu'à la destruction voire l'incendie pour des écarts trop élevés ! (Si pas de limiteur de courant dans le récepteur)

Mais bien pire : le plus dangereux est l'inversion de polarité !

Ex : les pinces et câbles pour relier les batterie de voitures entre elles :
Terminez toujours la mise en parallèle par le châssis, le risque d'explosion (acide sulfurique...) en cas d'inversion de polarité est bien réel !