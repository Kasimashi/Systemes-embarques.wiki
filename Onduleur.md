# Onduleur (Inverter)

Un **onduleur** est un dispositif électronique qui permet de **convertir une tension continue (DC) en une tension alternative (AC)**. Il est utilisé dans de nombreuses applications, comme l’alimentation de moteurs, les systèmes solaires, ou les alimentations sans coupure (UPS).

<img height="280" alt="image" src="https://github.com/user-attachments/assets/31610079-b8ad-4157-982c-bffcf4ceb37e" />


## 1. Principe de fonctionnement

- L’onduleur prend une **source DC**, par exemple une batterie ou un panneau solaire.
- Il génère une **tension AC** avec une certaine fréquence et amplitude, adaptée à la charge.
- La conversion se fait à l’aide de **commutateurs électroniques** comme des transistors MOSFET ou IGBT.

## 2. Types d’onduleurs

### a. Onduleur à onde carrée
- Produit une **tension AC approximative** en alternant entre +V et -V.
- Simple à réaliser mais **non adapté aux charges sensibles** (moteurs, électronique fine).

### b. Onduleur à onde sinusoïdale modifiée
- Approximation de la sinusoïde avec **paliers**.
- Meilleur que l’onde carrée pour la plupart des appareils domestiques.

### c. Onduleur à onde sinusoïdale pure
- Produit une **tension sinus parfaite**.
- Compatible avec toutes les charges AC, y compris les moteurs et l’électronique sensible.
- Plus coûteux et complexe à fabriquer.

## 3. Paramètres importants

- **Tension de sortie** : 120 V, 230 V, ou personnalisée selon les besoins.
- **Fréquence** : généralement 50 Hz ou 60 Hz selon les standards locaux.
- **Puissance** : exprimée en watts (W) ou volt-ampères (VA).
- **Régulation** : maintien d’une tension stable malgré la variation de charge.

## 4. Applications

- **Systèmes solaires photovoltaïques** : alimentation AC domestique à partir de panneaux DC.
- **Alimentations sans coupure (UPS)** : protection contre les coupures de courant.
- **Électronique et moteurs** : conversion DC vers AC pour faire tourner des moteurs à courant alternatif.
- **Véhicules électriques** : conversion de la batterie DC pour les moteurs AC.
