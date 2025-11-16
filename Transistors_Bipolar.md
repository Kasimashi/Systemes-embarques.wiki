# Transistor Bipolaires

Il s'agit en quelque sorte d'un interrupteur qu'on pilote **par rapport à un courant**.
Il peut servir aussi d'amplificateur de courant. Par la relation avec $\beta$ ou $hFE$ que l'on verra par la suite.

![image](https://github.com/user-attachments/assets/7d1a0f24-0535-4a28-be13-587394ba103a)

## Introduction

Un transistor bipolaire est un dispositif électronique à base de semi-conducteur dont le principe de fonctionnement est basé sur deux jonctions PN, l'une en direct et l'autre en inverse.

Il peut être de deux types NPN et PNP

![image](https://github.com/user-attachments/assets/08722410-5c99-4408-95d4-d6d4f6e824d9)

Moyen mémo : N**P**N P**N**P : 
- P pour tension positive (passant)
- N pour négatif (bloquant)

⚠️  **Le courant rentre par le collecteur et sort par l'émetteur, la base pilote.**

![image](https://github.com/user-attachments/assets/c59b17c0-32c0-43ce-9e0f-c4972c71d4c3)

Quelque soit l'état du transistor on a toujours : 

$iE = iC + iB$

## Le gain d'un transitor

Dans un transistor en régime linéaire on a :  $\beta = \frac{iC}{iB}$

Nommé $\beta$ : On le retrouve dans les datasheet sous le nom de hFE « Hybrid parameter forward current gain, common emitter » (gain de courant direct à paramètre hybride, émetteur commun) et qui est une mesure du gain CC d'un transistor à jonction. Ainsi, sur un multimètre, cela indique un mode dans lequel le multimètre peut mesurer (probablement de manière approximative) le HFE d'un transistor.

![image](https://github.com/user-attachments/assets/6bf80bae-4c75-4c30-ac22-85f9db9e721b)

Ce gain peut varier fortement d'un transistor à l'autre d'une même gamme. Pour s'assurer que le transistor est bien passant il faudra prendre de la marge par la suite sur ce gain.

On peut le mesurer avec un multimètre avec la fonction hFE : 

![image](https://github.com/user-attachments/assets/3bff207f-238f-4881-a168-388986a60abb)

## Tester un transistor au multimètre

Suivant le marquage du multimètre on sait s'il est du type NPN ou PNP.

On peut aussi le deviner en prenant les schémas équivalents pour chaque type de transistor.

Il suffit de mettre son multimètre en mode "diode" et de vérifier que le transistor correspond bien à deux diodes.
- Soit opposité si c'est un NPN
- Soit convergente si c'est un PNP 

![image](https://github.com/user-attachments/assets/b1baaca0-df59-4a81-b65d-f6a6905186b5)


# Le Transistor NPN

Analogie : le courant qui passe dans IB permet un "ajustement automatique de la valeur de la résistance du transistor" 
![image](https://github.com/user-attachments/assets/74d362d9-6a59-494d-9a39-c0551d0b61cf)

## Transistor bloqué / en régime linéaire / statique : 

Dans ce cas : ⚠️ $iC = \beta \times iB$⚠️

![image](https://github.com/user-attachments/assets/89ff75fb-246d-4f51-82c7-9535b8a9b8d5)

## Transistor saturé : 

$iC \neq \beta \times iB$

![image](https://github.com/user-attachments/assets/062c3f9c-216e-491a-a10b-e06d983408b7)


