# L'ADC

Un convertisseur analogique-numérique (ADC) produit un nombre numérique signé ou non signé de précision finie pour représenter approximativement la taille d'une tension analogique par rapport **à une tension de référence**.
La tension de référence est une tension fixe fournie par le circuit interne du microprocesseur ou par un circuit externe connecté à une broche du microprocesseur. **Il ne convertit pas une tension supérieure à la tension de référence**.

Les trois paramètres de performance clés des ADC sont : 
- **le taux d'échantillonnage** : Indique le nombre de convertion effectué par l'ADC par seconde. 
- **la résolution** : Entre 6 et 24 bits.
- **la dissipation de puissance.**

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/3c83bf26-2352-4a46-8973-a3bb7842fabd)

## Architecture de l'ADC

Il y a 3 principales architectures possibles concernant les ADC : 
- Les ADC **_sigma-delta_** : Pour les applications qui nécessite peu de vitesse d'échantillonnage mais une haute résolution. Typiquement moins de 100000 échantillons/secondes avec une résolution de 12 à 24 bites. Ils sont utilisés pour les applications audio ou encore largement utilisé dans les téléphones modernes. 
- Les ADC **_successive-approximation_** (SAR) : Pour les applications qui ont peu d'énergie. Typiquement moins de 5 millions d'échantillons/secondes.
- Les ADC **_pipelined_** : Pour les applications qui nécessite une vitesse d'échantillonnage importante. Typiquement : les oscilloscopes, les télévisions, les communications radars qui ont besoin d'une vitesse d'échantillonnage supérieur à 5 millions d'échantillons/secondes. Et typiquement une faible résolution inférieur à 18 bits. 

# Architecture SAR 

Généralement les ADC dans les microcontrôleurs sont des ADC de type SAR, Celui ci possède 2 composants majeurs : Le "Sample-and-hold amplifier" (SHA) : https://en.wikipedia.org/wiki/Sample_and_hold (https://www.falstad.com/circuit/circuitjs.html?startCircuit=samplenhold.txt) , et le "SAR digital quantization".

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/04e81e09-b6c6-4a33-819a-4d35984c69ec)

## Quantification numérique

La quantification numérique fonctionne comme suit. La logique de contrôle SAR utilise l'algorithme de recherche binaire pour trouver le numéro numérique (sortie ADC) qui représente la valeur d'entrée analogique la plus proche. 
La logique de contrôle SAR modifie dynamiquement la sortie du CAN de sorte que la sortie du convertisseur numérique-analogique (DAC) Vdac se rapproche progressivement de la tension d'entrée du DAC Vin.

- 1 : La conversion commence par régler la sortie DAC interne Vdac sur 1/2 Vref, puis compare la sortie DAC Vdac avec l'entrée ADC Vin.
- 2 : Si Vin est plus grand que 1/2 Vref, la logique SAR met le MSB du résultat ADC à 1. Sinon le MSB est mis à 0.
- 3 : Ensuite, si la tension DAC (Vdac) est mise 1 ou à 0 : à 3/4 Vref, ou 1/4 Vref (suivant la comparaison entre Vdac et Vin)
- 4 : Le proccess se répète jusqu'à que l'ensemble des bits de la sortie de l'ADC soit déterminé.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/67a9d06b-a3dc-41b4-be17-6488ff4a5a34)

Si l'ADC a une résolution de n bits, les conversions  prennent n steps pour être accomplis. Ainsi la résolution et la vitesse d'échantillonnage sont "en concurrence" : il faut trouver un bon compromis pour l'utilisation voulue.  Ex : Une haute résolution réduit la le taux d'échantillonnage de l'ADC. 


![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/ef613c1c-acb3-4593-9762-5a64b57db70e)
