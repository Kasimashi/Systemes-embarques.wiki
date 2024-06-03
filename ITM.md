# Instrumented Trace Macrocell (ITM)

Le Cortex-M3 / Cortex-M4 / Cortex-M7 intègre la macrocellule de trace instrumentée (ITM) qui fournit, avec la sortie de fil série (SWO), des capacités de trace pour le système de microcontrôleur. L'ITM dispose de 32 canaux de communication ; deux canaux de communication ITM sont utilisés par CMSIS pour sortir les informations suivantes :

ITM Channel 0 : implémente la fonction ITM_SendChar qui peut être utilisée pour une sortie de style printf via l'interface de débogage.
ITM Channel 31 : est réservé au noyau RTOS et peut être utilisé pour le débogage de la connaissance du noyau.

Remarques
Les canaux ITM comportent 4 groupes de 8 canaux chacun, chaque groupe pouvant être configuré pour des droits d'accès au niveau non privilégié.
Le canal ITM 0 peut être activé pour la tâche utilisateur.
Le canal ITM 31 n'est accessible qu'en mode privilégié à partir du noyau RTOS lui-même. Le canal ITM 31 a été sélectionné pour le noyau RTOS car certains noyaux peuvent utiliser le niveau Privilégié pour l'exécution du programme.





