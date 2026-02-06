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

# Exemple Driver LED

OSRAM HOMELIGHTING OPTOTRONIC DALI LT2 Driver de LED à courant constant 18 W 2.5 - 54 V dimmable 1 pc(s)

<img alt="image" src="https://github.com/user-attachments/assets/da9cce2e-3e96-4d02-a763-974adb150fad" />
