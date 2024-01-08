# Peripheral Reflex System

**Ceci est une SPECIFICITE Silicons-Labs** et ne concerne pas les processeurs du type TI, STM32, etc ...

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/ac22d302-bc5a-40ca-94f3-f8ba65cc2c82)

Le but de ce système est d'améliorer les performances du système en terme énergétique et en charge du CPU.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/679d7d0a-be8d-437b-b269-7b84eec8b459)

## Introduction

Le système Peripheral Reflex System (PRS) est un réseau qui permet aux différents modules périphériques de communiquer directement entre eux sans impliquer le MCU. Les modules périphériques qui envoient des signaux réflexes sont appelés **producteurs**. Le module PRS achemine ces signaux réflexes vers des périphériques grand public qui appliquent des actions en fonction des signaux réflexes reçus. Le format des signaux réflexes n'est pas
donné, mais les déclencheurs de front et d'autres fonctionnalités peuvent être appliqués par PRS.

## Aperçu

Un aperçu d'un canal et de la manière dont 4 périphériques différents peuvent être connectés au PRS est donné dans la Figure ci dessous. 

Le module PRS contient certains canaux d'interconnexion (voir le manuel de référence de l'appareil pour les canaux PRS disponibles), et chacun d'eux peut choisir entre tous les signaux réflexes de sortie proposés par les producteurs. Les consommateurs peuvent alors choisir quel canal PRS écouter et effectuer des actions basées sur les signaux réflexes acheminés via ce canal. Les signaux réflexes peuvent être à la fois des signaux d'impulsion et des signaux de niveau. Les impulsions PRS synchrones durent un cycle HFPERCLK ou HFBUSCLK et peuvent soit être envoyées par un producteur, par exemple une conversion ADC terminée, soit être générées à partir du détecteur de bord dans le canal PRS. Les signaux de niveau peuvent avoir une forme d'onde arbitraire, mais seront synchronisés avec le HFPERCLK.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/ae1e8fc7-6cce-4ce9-8eae-7bf1ee2fe597)

La figure ci dessus montre quatre périphériques connectés à deux canaux PRS. Sur un canal se trouvent TIMER0 et ADC0 et l'ACMP et TIMER1 sont connectés à un deuxième canal. Un débordement de TIMER0 peut démarrer une conversion unique ADC, et une sortie ACMP peut être utilisée comme entrée pour un canal de comparaison/capture sur TIMER1.

