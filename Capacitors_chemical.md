# 1. Condensateur chimique (électrolytique)

Un **condensateur chimique** est un composant électronique qui stocke de l’énergie électrique sous forme de charges.  
Il utilise un **électrolyte** (liquide ou solide), d’où le terme *chimique*.

## Constitution
- Anode en aluminium (ou tantale)
- Couche d’oxyde très fine (isolant)
- Électrolyte
- Cathode

⚠️ Il est **polarisé** : il possède une borne **+** et une borne **–** à respecter.

## Rôles principaux
- filtrage des tensions d’alimentation  
- lissage après redressement  
- stockage temporaire d’énergie  

# 2. Comparaison avec le condensateur céramique

## Condensateur chimique
**Avantages :**
- très grande capacité (µF → milliers de µF)  
- peu coûteux pour ces valeurs  
- efficace en basse fréquence  

**Inconvénients :**
- durée de vie limitée  
- sensible à la température  
- polarisé  
- encombrant  

## Condensateur céramique
**Avantages :**
- non polarisé  
- très fiable  
- supporte bien la chaleur  
- très bon pour hautes fréquences  

**Inconvénients :**
- capacité plus faible (pF → quelques µF)  
- certaines classes varient avec la tension (X7R, X5R)

## Tableau comparatif

| Caractéristique | Chimique | Céramique |
|-----------------|----------|-----------|
| Polarité        | Oui      | Non       |
| Capacité        | Très grande | Faible à moyenne |
| Fréquence       | Basse    | Haute |
| Durée de vie    | Limitée  | Très longue |
| Taille          | Grande   | Petite |

👉 En pratique, on associe souvent :
- chimique → filtrage lent / stockage  
- céramique → filtrage rapide  


# 3. Loi d’Arrhenius

La loi d’Arrhenius relie la **vitesse d’une réaction chimique** à la température :

$k = A e^{-\frac{E_a}{RT}}$

Avec :
- $k$ : vitesse de réaction  
- $A$ : constante  
- $E_a$ : énergie d’activation  
- $R$ : constante des gaz parfaits  
- $T$ : température en kelvins  

➡️ Quand la température augmente, $k$ augmente : la réaction est plus rapide.


# 4. Application aux condensateurs chimiques

Dans un condensateur chimique :
- l’électrolyte s’évapore  
- l’oxyde se dégrade  

Ce sont des phénomènes **chimiques** accélérés par la chaleur.  
Donc plus la température est élevée, plus le condensateur vieillit vite.

Règle pratique issue d’Arrhenius :
> **+10 °C → durée de vie divisée par 2**  
> **–10 °C → durée de vie multipliée par 2**

# 5. Exemple (loi d’Arrhenius appliquée)

Un condensateur est donné pour **2000 h à 105 °C**.  
On l’utilise à **65 °C**.

$L = 2000 \times 2^{\frac{105 - 65}{10}}$

$L = 2000 \times 2^4 = 32\,000\ \text{heures}$

➡️ Soit environ **3,6 ans** en fonctionnement continu.


# 🧠 À retenir
- Le condensateur chimique permet de grandes capacités mais vieillit avec la chaleur.  
- Le condensateur céramique est plus stable mais de faible capacité.  
- La loi d’Arrhenius explique pourquoi la température accélère le vieillissement.
