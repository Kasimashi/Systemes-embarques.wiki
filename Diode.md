# La diode

## Introduction

![image](https://github.com/user-attachments/assets/7342dbf6-9c96-4a09-be32-8aeb203cdc96)

## Caractéristique d'une diode

- Tension de seuil
- Tension de Breakdown (inverse) ou de claquage.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/aedf1f55-9fe0-45dd-88bf-a16d758dffec)

## La diode Zener

On reconnait la diode zener d'une autre diode par son symbole particulier : 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/7666f229-4cd2-4484-8cdf-1571edb3bafa)

**Elle est faite pour fonctionner en tension négative** ou positive (comme une diode normale). 

Dont voici une caractéristique type : 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/dabf69e3-a619-4baa-9e12-6c582310794f)

On peut se servir de cette diode comme d'un régulateur de tension. 

## La diode Schottky

A une chute de tension généralement comprise entre 0.15V et 0,45V.

- Possède une tension inverse plus faible qu'une diode classique.
- Un temps de commutation très rapide
- Puissance dissipé plus faible


![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/e261d4fb-329a-474e-a139-8608f1b815b7)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/14d29335-3929-4f3c-a5d8-6a3d1f0a8f0c)


Les diodes Schottky peuvent être utilisées pour protéger les circuits des régulateurs de toute application accidentelle d'une polarité inversée à l'entrée. La diode D1 est utilisée à cette fin dans l'exemple. Le principal avantage de la diode dans cette application est sa faible chute de tension directe. Une fonction plus importante offerte par une diode Schottky (D2 dans cet exemple) est le trajet de retour pour le courant dans l'inductance, L1, lorsque le commutateur est désactivé. D2 doit être une diode rapide connectée à l'aide d'un câblage court à faible inductance afin d'assurer cette fonction. Les diodes Schottky permettent d'obtenir les meilleures performances dans cette application pour des alimentations basse tension.

Les diodes Schottky peuvent également être utilisées dans des conceptions RF où leur commutation rapide, leurs faibles chutes de tension directe et leur faible capacité font d'elles des éléments utiles pour les détecteurs et les commutateurs échantillonneurs.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/bc5b33ae-5737-4bef-a453-6da35001465e)

## Diode CMS/SMD

![image](https://github.com/user-attachments/assets/cc145c00-abce-4601-8099-4090036e3e55)


## Diode de protection ESD

Présente à l'entrée des GPIO, elle assure la protection contre les décharges électrostatiques des broches.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/974d5bee-1755-4bc9-9a50-0bc7f52bac26)

## Tester une diode

https://fr.wikihow.com/tester-une-diode-%C3%A9lectroluminescente