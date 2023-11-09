# Batterie et Alimentation

## Décharge d'une batterie/pile

Tous les types de batteries ont un point commun : la tension a leur borne diminue ou augmente en fonction de leur niveau de charge. La tension sera maximale lorsque la batterie est totalement chargée et minimal lorsqu’elle est vide.

Cette relation entre tension et SOC dépend directement de la technologie de batterie utilisée. A titre d’exemple, le schéma ci dessous compare les courbes de décharge entre une batterie 48V au plomb et son équivalent Lithium Fer Phosphate (LiFePO4).

![Profil de décharge d'une batterie](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/de5dcc4b-f377-4c07-83a9-a283e76409af)

Exemple d'une Pile duracell ultra power : https://docs.rs-online.com/2a27/0900766b814ef4c0.pdf

### Arrêt d'un système électronique suite à décharge de sa batterie.

Exemple alimentation de la carte BRD4160A (équipé d'un EFR32MG1P132F256GM48) : D'après la datasheet : 

![brd4160a supply voltage](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/204b39c1-d858-4b68-80f0-9b48074de5e0)

#### Brown out reset

Lorsqu'un microprocesseur subit une baisse de tension, il se produit une réduction à court terme de la tension d'alimentation inférieure à ce qui est nécessaire pour un fonctionnement fiable. Une astuce efficace pour fiabiliser un microcontrôleur après son démarrage est d'utiliser le BOR, une solution souvent choisie pour résoudre les problèmes d'alimentation. Il est courant que les microcontrôleurs disposent d'un circuit de protection qui mesure la tension d'alimentation et se réinitialise lorsqu'il détecte des niveaux de tension faibles.

### Mesure d’état de charge (SoC) par méthode OCV (Open Circuit Voltage ou Tension en circuit ouvert)

En reprenant la figure ci dessus on remarque que les batteries Lithium-ion ont une courbe de décharge beaucoup plus « plate », celà signifie que pour une large plage de fonctionnement, la tension aux bornes de la batterie évolue très faiblement.
La technologie Lithium Fer Phosphate (LiFePO4) possède la courbe de décharge la plus plate, ce qui rend très difficile l’estimation du SoC sur une simple mesure de tension. En effet, l’écart de tension est si faible entre deux niveaux de charge, qu’il n’est pas possible d’estimer avec grande précision l’état de charge.

Le diagramme ci dessous montre que la différence de mesure de tension entre une valeur de SOC de 40% et 80% est de 6.0V pour la technologie Plomb acide, tandis qu’elle n’est que de seulement 0.5V pour le Lithium-Fer Phosphate !

![Estimation du SOC par méthode OCV](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/ad9e17f0-6b3c-4a5a-ba5e-d0157c4b9817)


Cependant, il est possible d’utiliser des indicateurs de charge étalonnés spécifiquement pour les batteries lithium fer phosphate (LiFePO4). Une mesure précise, couplée à une courbe de charge modélisée, permet d’obtenir des mesures de SoC avec une précision de 10%.
![Afficheur d’état de charge étalonné pour batterie LiFePO4 12V/24V](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/9c2d0592-6d51-463a-92cb-2b039ac037d7)

### Mesure d’état de charge (SoC) par compteur de Coulomb

Pour suivre l’état de charge lors de l’utilisation de la batterie, la méthode la plus intuitive consiste à suivre le courant en l’intégrant durant l’utilisation des cellules. Cette intégration donne de manière directe la quantité de charges électriques injectées ou soutirées à la batterie permettant ainsi de quantifier précisément le SoC de la batterie.

Contrairement à la méthode OCV, cette méthode est en mesure de déterminer l’évolution de l’état de charge pendant l’utilisation de la batterie. Elle ne nécessite pas que la batterie soit au repos pour effectuer une mesure précise.

![Compteur de Coulomb](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/471f0ab7-9a0c-4f3a-8b08-cb5094919dfb)

Bien que la mesure du courant soit effectuée par une résistance de précision, de faibles erreurs de mesures interviennent, liées à la fréquence échantillonnage de la mesure. Pour corriger ces erreurs marginales, le compteur de Coulomb est ré-étalonné automatiquement à chaque cycle de charge.

Les mesures de SoC effectuées par comptage de coulomb permettent une erreur de mesure inférieure à 1%, ce qui permet une indication très précise de l’énergie restante dans la batterie. Contrairement à la méthode OCV, le comptage de coulomb est indépendant des fluctuations de puissance délivrée par la batterie (qui engendrent des chutes de tension de la batterie), et la précision reste constante quelque soit l’utilisation de la batterie.

![Compteur de Coulomb](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/103844a0-0ffe-4632-8ff2-cec7f5cf6017)

## Références

https://www.powertechsystems.eu/fr/home/technique/mesurer-letat-de-charge-soc-dune-batterie-lithium-ion/

