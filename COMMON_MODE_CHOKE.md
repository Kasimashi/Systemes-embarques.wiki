# 🔄 Common Mode Chokes (CMC) 

## 📘 Qu’est-ce qu’un Common Mode Choke ?
Un **Common Mode Choke (CMC)** ou **self de mode commun** est un composant passif conçu pour **réduire les interférences électromagnétiques (EMI)** en **mode commun** sur des lignes de signal ou d’alimentation.

Il est très utilisé pour améliorer la **compatibilité électromagnétique (CEM)**.

<img height="1024" alt="image" src="https://github.com/user-attachments/assets/997a3f81-3379-4f02-bf7e-12e02dbe969e" />

## ⚡ Les deux types de courants sur une paire de fils

### ✔️ Mode différentiel (utile)
- Le courant circule **dans des directions opposées** sur les deux conducteurs.  
- Les champs magnétiques **s’annulent**.
- Le signal utile traverse le CMC **sans être freiné**.

### ❌ Mode commun (parasite)
- Le courant parasite circule **dans le même sens** sur les deux conducteurs.
- Les champs magnétiques **s’ajoutent**.
- Le CMC présente alors une **grande inductance**, ce qui **bloque** le bruit haute fréquence.

---

## 🎯 Rôle d’un Common Mode Choke
- **Laisser passer le signal utile** (mode différentiel)
- **Atténuer le bruit HF** circulant en mode commun
- Empêcher un câble de **rayonner du bruit** comme une antenne
- Protéger les circuits contre les **perturbations extérieures**

En résumé :  
> **Il bloque le bruit sans toucher au signal.**

---

## 📍 Où les utilise-t-on ?
- Câbles d’alimentation (AC et DC)
- USB, HDMI, Ethernet, CAN, RS-485
- Sorties de carte vers le monde extérieur
- Lignes sensibles en environnement bruyant

---

## 🧪 Comment choisir un CMC ?
- **Impédance en mode commun** (à la fréquence du bruit)
- **Courant maximum**
- **Résistance série** (pour éviter les pertes)
- **Compatibilité avec le type de signal** (ex : haut débit USB 3, Ethernet)

---

## 🔍 Différence avec une ferrite bead
| Composant | Agit sur | Utilisation typique |
|-----------|----------|---------------------|
| **Ferrite bead** | Mode différentiel | Filtrage simple d’une seule ligne |
| **Common Mode Choke** | Mode commun | Filtrage du bruit sur une paire de lignes |

---

Si tu veux, je peux aussi t’expliquer la différence entre mode commun et mode différentiel avec un schéma simple, ou t’aider à choisir un CMC adapté à ton projet.
