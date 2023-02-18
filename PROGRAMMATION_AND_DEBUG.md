# Programmation et debug d'une carte électronique.

## Qu'est-qu'un débogueurs ?

Les débogueurs, en termes simples, sont des dispositifs qui traduisent les commandes envoyées par le PC (par exemple, via le protocole USB) dans le langage (par exemple, le protocole SWD ou JTAG) compris par les microcontrôleurs (le périphérique à l'intérieur du microcontrôleur qui est responsable de charger le code et contrôler l'exécution pour être exact).

## SWD ou JTAG ?

Le tableau ci-dessous présente les principales différences entre les normes SWD et JTAG.

  | SWD | JTAG
-- | -- | --
Pin count | 2 | 4
Functionalities | Only programming and debugging | Programming, debugging and Boundary scanning for production tests
Supported CPU architectures | Only ARM | JTAG is an independent group and hence is supported by many architectures not just limited to ARM
Topology | Star | Daisy chained
Special features | Printing debug info via debug port | not supported

### Quand choisir SWD plutôt que JTAG

Regardons quelques scénarios où vous pouvez choisir SWD

- Si la conception de vos schémas/cartes est suffisamment simple pour être testée sans la capacité de balayage des limites de JTAG (les BGA rendent les choses plus difficiles !)
- Les performances de débogage sont plus importantes que les tests de production, car votre appareil est axé sur la recherche plutôt que sur la production de masse !
- Votre produit a des contraintes de dimensions, alors le gain de place par la présence de 2 broches supplémentaires en JTAG par rapport au SWD peut être un avantage
- Votre conception matérielle est trop complexe et vous ne pouvez pas acheminer les 2 signaux supplémentaires vers le microcontrôleur

### Quand choisir JTAG plutôt que SWD

Regardons quelques scénarios où vous pouvez choisir JTAG

- La conception de votre matériel est très complexe et vous avez besoin de la capacité d'analyse des limites pour exécuter des tests de production
- Votre appareil va être produit en série
- Vous pensez que les performances de débogage de JTAG sont suffisantes pour votre cas d'utilisation
- L'augmentation de la taille due aux broches et aux routes supplémentaires sur la conception de votre PCB n'est pas un gros problème pour votre appareil.


Mais alors, si les deux options sont disponibles pour vous dans votre microcontrôleur, comment pouvez-vous prendre une décision ? La réponse à celle-ci est simple, il suffit de garder le microcontrôleur en mode SWD pendant la programmation et de passer en JTAG pendant les tests de production !

