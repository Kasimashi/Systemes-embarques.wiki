## La connection SWD

SWD est l'acronyme de Serial Wire Debug, c'est une interface utilisant trois fils SWDIO et SWCLK et GND, c'est une alterative à l'utilisation du JTAG

## La connection JTAG (Joint Test Action Group) ou Boundary Scan: Port d'accès de test

Le bus JTAG est un bus série synchrone composé des cinq signaux de contrôle suivants :

- TMS, (Test Mode Select) Signal d'activation de la communication JTAG,
- TCK, (Test ClocK) Horloge,
- TDI, (Test Data Input) Entrée des données,
- TDO, (Test Data Output) Sortie des données,
- TRST, (Test ReSeT) Réinitialisation. Ce signal optionnel est actif au niveau bas.

Il est à noter que certaines applications plus modernes sont dotées de signaux additionnels, tels que :

- RTCK, (Returned Test Clock) Signal optionnel permettant de dialoguer sur une fréquence automatiquement corrigée. Plutôt qu'un réglage manuel en Hz
- NRST, (Neutral Test Reset) Réinitialisation neutre matérielle. Signal commutant tout le matériel sur un statut connu du programmeur afin d'initier une communication plus facilement.