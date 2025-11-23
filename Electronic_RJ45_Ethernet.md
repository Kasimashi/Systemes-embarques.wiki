# Ethernet et l'électronique

# Connecteur Ethernet et électronique sur le BeagleBone Black

Cet exemple explique le **connecteur Ethernet (RJ45) et l’électronique associée** sur un BeagleBone Black.

## 1. Connecteur Ethernet RJ45

Le BeagleBone Black utilise un **connecteur RJ45 standard 8P8C**, compatible **10/100 Mbps**.

| Broche | Signal (Fast Ethernet) |
|--------|----------------------|
| 1      | TX+                  |
| 2      | TX-                  |
| 3      | RX+                  |
| 4      | NC / PoE             |
| 5      | NC / PoE             |
| 6      | RX-                  |
| 7      | NC / PoE             |
| 8      | NC / PoE             |

- Les broches 1-2 transmettent les données (TX), les 3-6 reçoivent (RX).  
- Les broches 4,5,7,8 peuvent servir à PoE mais ne sont pas utilisées sur le BeagleBone.

---

## 2. Transformateur / Magnetics

Entre le connecteur RJ45 et le PHY se trouve un **transformateur Ethernet (magnetics)** :

- Fournit **isolation galvanique** entre la carte et le réseau.
- Protège contre les surtensions et boucles de masse.
- Transmet les signaux différentielles.
- Souvent intégré dans les connecteurs "magjack" comme le **Würth 7499010211A**. (https://www.we-online.com/components/products/datasheet/7499010211A.pdf)

## 3. Circuit intégré PHY

Le BeagleBone Black utilise un **LAN8720** pour le PHY :

- Convertit les signaux numériques du MAC en signaux Ethernet physiques.
- Gère la **négociation de vitesse** et le duplex.
- Communique avec le processeur via le **RMII**.
- Contrôle les LEDs RJ45 (Link/Activity, vitesse).