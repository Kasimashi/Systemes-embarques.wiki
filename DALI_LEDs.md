# Piloter une LED avec un driver DALI

## 1. Qu’est-ce qu’un driver DALI ?
- **DALI** = Digital Addressable Lighting Interface  
- C’est un protocole de communication **numérique** pour l’éclairage.  
- Il permet de contrôler **des luminaires à LED** individuellement ou par groupe depuis un contrôleur.  
- Le driver DALI fournit **un courant constant** à la LED, ce qui est essentiel pour sa sécurité et sa durée de vie.

## 2. Comment ça marche pour la LED ?

1. La LED **a besoin d’un courant constant** pour fonctionner correctement.
2. Le driver DALI agit comme un **régulateur de courant** :
   - Il reçoit des commandes numériques (allumer, éteindre, graduer)
   - Il ajuste le **courant fourni à la LED** selon la commande
3. Le protocole DALI transmet des informations sur :
   - l’intensité lumineuse (gradateur)
   - l’état marche/arrêt
   - parfois la couleur si c’est une LED RGB
4. La LED ne subit jamais de surtension : le driver **protège automatiquement** la LED.

## 3. Comparaison avec une LED simple

| LED simple avec résistance | LED pilotée par driver DALI |
|----------------------------|----------------------------|
| Courant limité par résistance | Courant constant contrôlé numériquement |
| Pas de contrôle à distance | Contrôle à distance et gradation possible |
| Risque de griller si tension trop élevée | Sûre, le driver régule tout |
| Gradation difficile | Gradation facile, précise et uniforme |

## 4. Schéma simplifié

[Contrôleur DALI] <--DALI bus--> [Driver DALI] --courant constant--> [LED]

- Le **bus DALI** transporte le signal numérique  
- Le **driver** convertit ce signal en courant constant pour la LED  

## 5. Points clés à retenir
- Une LED **se pilote toujours en courant**.  
- Le driver DALI fournit ce courant et le contrôle numérique.  
- Grâce au driver, tu peux :
  - graduer la lumière sans endommager la LED  
  - contrôler plusieurs LEDs individuellement sur le même bus  
  - protéger la LED contre les surtensions et surintensités

# Exemple OSRAM Optotronic DALI LED

<img width="1440" height="1440" alt="image" src="https://github.com/user-attachments/assets/6ae271b1-5296-4aaf-af48-d42130a84df3" />

## 1. Identification
- **Modèle :** OPTOTRONIC® INTELLIGENT OT 15/220-240/1 LT2  
  - OT = Optotronic  
  - 15 = puissance nominale en W (15 W)  
  - 220-240 = tension secteur d'entrée (V AC)  
  - 1 LT2 = version / type de driver

- **Marque :** OSRAM

## 2. Type et usage
- **DALI** : Le driver est contrôlable via le protocole DALI (Digital Addressable Lighting Interface).  
- **Constant Current LED Power Supply** : Il fournit un **courant constant** pour piloter la LED.  
- **SELV** : Safety Extra Low Voltage, tension de sortie sécurisée pour éviter tout risque électrique.

## 3. Entrée (Input)
- **U_in:** 220–240 V, 50/60 Hz → tension secteur normale  
- **I_in:** 0.12 – 0.95 A → courant consommé selon charge  
- **P_in:** 7.5–54 W → puissance absorbée selon la charge  
- **Facteur de puissance:** 0.95 typique  
- **Température de fonctionnement :** -20°C à +50°C

## 4. Sortie (Output)
- **U_OUT = 60 V max** → tension maximale que le driver peut fournir à la LED  
- **I_OUT:** 150 – 1050 mA → courant constant réglable pour la LED (via LEDSet)  
- **LEDSet / LED aux** → broches pour ajuster le courant de sortie

## 5. Connexions
### Entrée secteur :
- Bornes 1 & 2 : phase et neutre (L/N)  

### DALI :
- Bornes 3 & 4 : bus DALI (DA/DA)  

### Sortie LED :
- Bornes 23 & 24 : +LED / –LED (courant constant vers la LED)  

### Réglage du courant :
- LEDSet : borne spéciale pour régler le courant via résistance externe ou potentiomètre

## 6. Symboles importants
- ⚡ = attention haute tension secteur  
- ✅ CE, EAC, EL : certifications de sécurité et compatibilité  
- 🔄 Triac / dimmer compatible → permet gradation via DALI

## 7. Points clés
- Ce driver convertit le **230 V AC secteur** en **courant constant** pour LED (15 W max).  
- Le courant peut être ajusté via DALI ou LEDSet.  
- Sécurité SELV : la sortie LED est sécurisée même en cas de contact accidentel.  
- Compatible gradation numérique et contrôle intelligent DALI.
