# Amplificateur faible bruit (LNA)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/081cc34d-d680-492a-bb6a-b1cc06bfd48d)

La fonction de l'amplificateur à faible bruit est d'acquérir le signal incertain et extrêmement faible de l'antenne, généralement de l'ordre de microvolts ou en dessous de -100 dBm, puis de l'amplifier à un niveau plus approprié, d'environ un demi-volt à un volt (Figure 1). À titre d'exemple, dans un système de 50 Ω, une valeur de 10 μV équivaut à -87 dBm et 100 μV à -67 dBm.

Même si fournir ce gain ne constitue pas un défi majeur dans l'électronique moderne, l'opération peut être sévèrement compromise par tout bruit que l'amplificateur à faible bruit peut ajouter à un faible signal d'entrée. Ce bruit peut anéantir tous les bénéfices de l'amplification ajoutée par l'amplificateur à faible bruit.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/49be1f16-c518-4b87-a726-ec727c0cb309)

Figure 1 : L'amplificateur à faible bruit sur le chemin de réception et l'amplificateur de puissance sur le chemin de transmission se connectent à l'antenne via un duplexeur, qui sépare les deux signaux pour empêcher que la sortie relativement puissante de l'amplificateur de puissance surcharge l'entrée sensible de l'amplificateur à faible bruit. (Source de l'image : DigiKey)

## Exemple Tranceiver SX1261 (LoRa & FSK)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/55ceab19-0349-4d9f-b958-d253222c3e18)

