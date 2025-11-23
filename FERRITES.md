
# Ferrites pour PCB — C’est quoi et à quoi ça sert ?

## 🎯 Rôle principal
Les **ferrites pour PCB** (ou *ferrite beads*) sont de petits composants destinés à **réduire le bruit haute fréquence** et les **interférences électromagnétiques (EMI)** dans un circuit électronique.

## 🔧 À quoi ça sert ?
- **Filtrer le bruit HF** généré par :
  - alimentations à découpage,
  - microcontrôleurs,
  - signaux rapides (USB, horloges, moteurs…).
- **Limiter les émissions EMI** pour respecter les normes CEM.
- **Protéger les circuits sensibles** :
  - sections analogiques,
  - modules RF,
  - ADC/DAC.
- **Isoler des domaines d’alimentation** :
  - analogique ↔ numérique,
  - RF ↔ puissance, etc.


## 🧲 Comment ça fonctionne ?
Une ferrite se comporte comme :
- **faible résistance en basse fréquence (DC)** → laisse passer l’alimentation ou le signal utile ;
- **forte impédance en haute fréquence** → atténue ou dissipe le bruit HF.

En pratique : c’est un **filtre passe-bas simple et très compact**.

## 📌 Où les mettre sur un PCB ?
- Sur les **entrées d’alimentation** (USB, jack…)
- Entre **alimentation principale et sous-alimentation analogique**
- En série sur des lignes **bruyantes** ou **sensibles**
- Près des **connecteurs** pour limiter les interférences sortantes/entrantes

## 🧪 Comment choisir une ferrite ?
- **Impédance cible** (souvent exprimée à 100 MHz, ex. 600 Ω)
- **Courant maximal** supporté
- **Résistance DC (RDC)** la plus faible possible
- **Boîtier** (0603, 0805, etc.)