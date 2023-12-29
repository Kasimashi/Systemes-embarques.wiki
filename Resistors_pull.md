# Résistances de pull up et pull down

## Résistance de pull up

Elle permet de définir à coup sûr l'état d'une sortie / entrée. Dans le cas suivant l'entrée du MCU est à Vcc quand S1 n'est pas appuyé et à GND quand on appui sur S1. On parle ici d'un pull-up.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/2ea50a03-dcda-43b6-8c0c-41453f9614b5)

Attention il est très probable qu'une résistance de pull-up ou pull down soit câblé dans le MCU directement. Pour cela il faut se référencer au datasheet du MCU. Et au code source. 

## Déterminer la valeur de la résistance

Une résistance de valeur 10 kΩ était recommandée, mais sans justification. Et pourquoi pas 20 ou 30 kΩ, voire plus ? Et avec 1 kΩ, ça ne fonctionne plus ?


