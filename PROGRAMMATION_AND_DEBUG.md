# Programmation et debug d'une carte électronique.

Le tableau ci-dessous présente les principales différences entre les normes SWD et JTAG.

  | SWD | JTAG
-- | -- | --
Pin count | 2 | 4
Functionalities | Only programming and debugging | Programming, debugging and Boundary scanning for production tests
Supported CPU architectures | Only ARM | JTAG is an independent group and hence is supported by many architectures not just limited to ARM
Topology | Star | Daisy chained
Special features | Printing debug info via debug port | not supported

## Qu'est-qu'un débogueurs ?

Les débogueurs, en termes simples, sont des dispositifs qui traduisent les commandes envoyées par le PC (par exemple, via le protocole USB) dans le langage (par exemple, le protocole SWD ou JTAG) compris par les microcontrôleurs (le périphérique à l'intérieur du microcontrôleur qui est responsable de charger le code et contrôler l'exécution pour être exact).
