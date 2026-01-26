# ⚡ L’électricité en triphasé — explication simple

## 1. C’est quoi le triphasé ?
Le **courant triphasé** est un système de distribution électrique basé sur **trois courants alternatifs** :
- de **même fréquence**
- de **même tension**
- **déphasés de 120°** les uns par rapport aux autres

👉 Au lieu d’une seule phase (monophasé), on en a **trois**.

## 2. Pourquoi utiliser le triphasé ?
Le triphasé est surtout utilisé quand on a besoin de **plus de puissance** ou de **meilleure stabilité**.

### Avantages principaux :
- 🔌 **Plus de puissance** disponible
- ⚙️ **Meilleur rendement** des moteurs électriques
- 📉 **Moins de pertes** dans les câbles
- 🔄 **Couple moteur régulier** (pas d’à-coups)

C’est pour ça qu’on le trouve souvent :
- en **industrie**
- dans les **ateliers**
- pour les **gros moteurs**, pompes, compresseurs, ascenseurs


## 3. Triphasé vs monophasé
| Monophasé | Triphasé |
|---------|---------|
| 1 phase | 3 phases |
| 230 V | 400 V entre phases |
| Habitations classiques | Industrie / équipements puissants |
| Puissance limitée | Puissance élevée |


## 4. Les tensions en triphasé
Dans un réseau triphasé standard (France / Europe) :
- **230 V** entre **une phase et le neutre**
- **400 V** entre **deux phases**

📐 La relation est :

$U_{ph-ph} = \sqrt{3} \times U_{ph-n}$


## 5. Les schémas de connexion

<img width="686" height="386" alt="image" src="https://github.com/user-attachments/assets/aecd16d2-eff6-4263-b7fe-c397446433df" />

### Connexion étoile (Y) ⭐ 
- Chaque phase reliée à un point commun (neutre)
- Tension plus faible par phase
- Courant plus faible

### Connexion triangle (🔺)
- Les phases sont reliées entre elles
- Pas de neutre
- Plus de puissance

### ⭐ / 🔺 : Quand utiliser étoile ou triangle ?

#### 🔑 Règle principale
On se base toujours sur la **plaque signalétique du moteur**.

Cela signifie :
- **230 V en triangle (Δ)**
- **400 V en étoile (Y)**


#### ⚙️ Cas typiques (réseau 400 V)

| Plaque moteur | Couplage à utiliser |
|----------------|--------------------|
| 230 / 400 V | ⭐ Étoile |
| 400 / 690 V | 🔺 Triangle |


#### Connexion étoile (Y) ⭐

##### Quand l’utiliser ?
- Quand la **tension du réseau est élevée**
- Pour le **démarrage des moteurs** (démarrage étoile/triangle)

##### Effets électriques :
- Tension par enroulement = tension ligne / √3  
- Courant réduit  
- Couple réduit (~⅓)

👉 Avantage :  
- Faible courant de démarrage  

👉 Inconvénient :  
- Moins de couple et de puissance

#### Connexion triangle (Δ) 🔺 

##### Quand l’utiliser ?
- Quand le moteur doit fournir sa **puissance nominale**
- Quand la **tension réseau correspond à la tension nominale du moteur**

👉 Avantages :
- Pleine puissance  
- Couple maximal  

👉 Inconvénient :
- Courant plus élevé

#### 🔄 Démarrage étoile/triangle
Utilisé pour les moteurs puissants :

1. Démarrage en **étoile** → courant faible  
2. Après quelques secondes, passage en **triangle** → fonctionnement normal

⚠️ Condition :
> Le moteur doit être conçu pour fonctionner en **triangle à la tension du réseau**

Donc :
- moteur **400/690 V**
- réseau **400 V**

✔️ compatible


#### Mémo rapide

| Réseau | Plaque moteur | Couplage |
|--------|----------------|-----------|
| 400 V | 230 / 400 V | ⭐ Étoile |
| 400 V | 400 / 690 V | 🔺 Triangle |
| Démarrage doux | moteur 400/690 V | ⭐ → 🔺 |

## 6. Pourquoi les phases sont décalées de 120° ?
Parce que ça permet :
- une **puissance quasi constante** dans le temps
- un **champ magnétique tournant** naturel
- le fonctionnement simple et efficace des moteurs

🔄 Résultat : le moteur tourne tout seul, sans système de démarrage compliqué.


## 7. Exemple concret
Un moteur triphasé de **5 kW** :
- tire moins de courant qu’un moteur monophasé équivalent
- chauffe moins
- dure plus longtemps


## 8. En résumé
- Le triphasé = **3 phases décalées de 120°**
- Plus puissant et plus stable que le monophasé
- Indispensable pour les moteurs et fortes puissances
- Tensions typiques : **230 V / 400 V**

Si tu veux, je peux aussi te faire :
- un **schéma visuel**
- une **explication encore plus simple**
- ou un **comparatif avec calculs**
