# Disjoncteur

![image](https://github.com/user-attachments/assets/e0433642-396a-48ce-a2e5-58f58f192b10)


Chaque disjoncteur divisionnaire est installé au départ d’un circuit. Dès qu’il détecte un problème, le disjoncteur coupe tout de suite le courant afin d’éviter échauffements et risques d’incendie. Il agit en cas de :

- Court-circuit : par exemple lorsque les fils de phase et de neutre se touchent
- Surchauffe : lorsque l’intensité des appareils branchés est trop importante et que **les câbles se mettent à chauffer**
Il peut ensuite être réarmé d’une simple pression sur sa manette, à condition d’avoir d’abord éliminé le défaut - par exemple débrancher un appareil -

## 1️⃣ Les deux parties du mécanisme

<img width="600" height="401" alt="image" src="https://github.com/user-attachments/assets/e544584c-9693-4496-9f6b-da263d449be5" />

### **A) Protection thermique**
- Protège contre les **surcharges prolongées**.
- Composant principal : **bilame métallique**.
- **Fonctionnement** :
  1. Le courant traverse la bilame.
  2. La bilame chauffe proportionnellement au courant.
  3. Si le courant dépasse la valeur nominale pendant un certain temps, la bilame se **déforme**.
  4. Cette déformation actionne le mécanisme et ouvre les contacts.

> ⚡ Plus le courant est élevé, plus la bilame chauffe vite → déclenchement plus rapide.

---

### **B) Protection magnétique**
- Protège contre les **courants de court-circuit** (très élevés et instantanés).
- Composant principal : **solénoïde ou bobine**.
- **Fonctionnement** :
  1. Le courant traverse la bobine.
  2. Si le courant dépasse un seuil (selon la courbe B, C ou D), le champ magnétique attire un **cliquet ou axe métallique**.
  3. Ce mouvement déclenche instantanément l’ouverture des contacts.

> ⚡ Protection quasi **instantanée**, contrairement à la bilame.


## Apprendre à lire un disjoncteur

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/8d08ee0e-7fb8-4eca-a92a-837587e633ff" />


## Courbes de déclenchements

### Explications

Un disjoncteur protège un circuit électrique en coupant le courant lorsqu’il dépasse un certain seuil.
La courbe (ou caractéristique de déclenchement) indique combien de temps le disjoncteur mettra à se déclencher selon l’intensité du courant.
Axe vertical : intensité du courant (en fois le courant nominal, In)
Axe horizontal : temps avant déclenchement

Il existe plusieurs types de courbes : B, C, D, K, Z… selon le type de charge à protéger.

<img width="450" height="450" alt="image" src="https://github.com/user-attachments/assets/b4ed8c39-d2b9-46a2-b3ca-b350fa1f3df9" />

### Les courbes les plus courantes

| Courbe | Caractéristique          | Utilisation typique                                    |
|--------|-------------------------|-------------------------------------------------------|
| B      | Déclenche entre 3 et 5×In | Circuits domestiques, prises, éclairage             |
| C      | Déclenche entre 5 et 10×In | Appareils avec petites charges inductives, moteurs légers |
| D      | Déclenche entre 10 et 20×In | Moteurs puissants, transformateurs, gros appareils avec courant d’appel élevé |
| K      | Déclenche entre 8 et 12×In | Moteurs avec couple élevé et démarrage fréquent     |
| Z      | Déclenche entre 2 et 3×In  | Protection d’électronique sensible, charges très fragiles |

### Exemple concret

Si vous avez un disjoncteur C16 (16 A, courbe C) :
Le courant nominal est 16 A.
Pour un courant supérieur à 5 × 16 = 80 A, il se déclenchera très rapidement.
Pour un petit dépassement, comme 20 A, il ne déclenchera pas immédiatement, il faut que cela dure plusieurs minutes.
La courbe permet donc de laisser passer les surintensités temporaires (comme le démarrage d’un moteur) sans déclencher le disjoncteur inutilement.

### Comment choisir

- B : circuits domestiques classiques
- C : circuits avec petits moteurs ou transformateurs
- D : circuits industriels avec gros moteurs ou machines à fort courant d’appel

💡 Astuce : si le disjoncteur saute trop souvent, c’est peut-être qu’il n’a pas la bonne courbe.

### Pouvoir de coupure d’un disjoncteur

Le **pouvoir de coupure** (Icu) est le **courant maximal de court-circuit** qu’un disjoncteur peut interrompre **en toute sécurité**.  
- Exprimé en **kA**.  
- Indispensable pour éviter **incendies ou dommages** en cas de court-circuit.

#### Choix du disjoncteur
- Estimer le courant de court-circuit maximal du réseau.  
- Choisir un disjoncteur avec **Icu ≥ courant de court-circuit**.  

| Paramètre          | Explication                         |
|-------------------|-----------------------------------|
| Pouvoir de coupure | Courant max qu’il peut interrompre |
| Unité              | kA                                 |
| Usage              | Sécurité contre les courts-circuits |

## Classe de limitation d’un disjoncteur

La **classe de limitation** (ou **classe de rupture**) indique **la capacité d’un disjoncteur à limiter le courant de court-circuit** dans un réseau lorsqu’il se déclenche.

---

### 1️⃣ Définition
- Lors d’un court-circuit, le courant peut atteindre une valeur très élevée avant d’être coupé.  
- Un disjoncteur **limitateur** réduit le courant maximal qui circule, protégeant ainsi :
  - Les conducteurs
  - Les équipements en aval
  - Le réseau électrique

---

### 2️⃣ Classes de limitation courantes

| Classe | Courant de pointe maximum par rapport au Icu |
|--------|--------------------------------------------|
| **gG / 1** | 1,8 × Icu |
| **2**      | 2 × Icu   |
| **3**      | 2,5 × Icu |
| **4**      | 3 × Icu   |

> Plus la classe est basse, plus le disjoncteur limite efficacement le courant de court-circuit.

---