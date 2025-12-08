# 🧵 Tableau récapitulatif complet des AWG  
*(American Wire Gauge)*

<img width="800" alt="image" src="https://github.com/user-attachments/assets/6993927c-aa60-47b0-8a50-0135cc8fb596" />


Le système **AWG (American Wire Gauge)** est une norme américaine qui définit le **diamètre** et la **section** des fils électriques.  
📌 **Plus le numéro AWG est petit, plus le fil est gros, et plus il peut transporter de courant.**

---

# 📘 1. Principes du système AWG

- AWG = *American Wire Gauge*  
- Utilisé principalement en Amérique du Nord et en électronique  
- Basé sur une progression logarithmique  
- **AWG ↓ → diamètre ↑ → résistance ↓ → courant ↑**

Exemple :  
- AWG 30 = fil très fin (signaux)  
- AWG 10 = fil très gros (fort courant)

---

# 📏 2. Tableau complet AWG → Diamètre, Section, Courant conseillés

| AWG | Diamètre (mm) | Section (mm²) | Résistance (Ω/km) | Courant max conseillé (A)* |
|-----|----------------|----------------|----------------------|-----------------------------|
| 40 | 0.079 | 0.006 | 1070 | 0.05 |
| 38 | 0.100 | 0.010 | 675 | 0.08 |
| 36 | 0.127 | 0.013 | 430 | 0.1 |
| 34 | 0.160 | 0.021 | 270 | 0.14 |
| 32 | 0.202 | 0.032 | 170 | 0.2 |
| 30 | 0.255 | 0.050 | 110 | 0.5 |
| 28 | 0.321 | 0.080 | 67 | 0.8 |
| 26 | 0.405 | 0.130 | 42 | 1.0 |
| 24 | 0.511 | 0.205 | 26 | 1.5 |
| 22 | 0.644 | 0.326 | 16 | 3.0 |
| 20 | 0.812 | 0.518 | 10 | 5.0 |
| 18 | 1.024 | 0.823 | 6.4 | 7.0 |
| 16 | 1.291 | 1.31 | 4.0 | 10 |
| 14 | 1.628 | 2.08 | 2.5 | 15 |
| 12 | 2.053 | 3.31 | 1.6 | 20 |
| 10 | 2.588 | 5.26 | 1.0 | 30 |
| 8  | 3.264 | 8.37 | 0.63 | 40 |
| 6  | 4.115 | 13.3 | 0.40 | 55 |
| 4  | 5.189 | 21.1 | 0.25 | 70 |
| 2  | 6.544 | 33.6 | 0.16 | 95 |
| 1  | 7.348 | 42.4 | 0.13 | 110 |
| 0 (1/0) | 8.251 | 53.5 | 0.10 | 150 |
| 00 (2/0) | 9.266 | 67.4 | 0.08 | 175 |
| 000 (3/0) | 10.40 | 85.0 | 0.063 | 200 |
| 0000 (4/0) | 11.68 | 107 | 0.050 | 230 |

\* *Courants typiques pour câbles cuivre isolés en utilisation continue.  
Les valeurs exactes dépendent de la température, du type d’isolation, de la ventilation, et des normes locales.*

---

# 🔍 3. Comment lire un AWG ?

- **AWG 24** → Diamètre 0,51 mm → ~1,5 A  
- **AWG 20** → Diamètre 0,81 mm → ~5 A  
- **AWG 10** → Très gros → ~30 A  
- **AWG 30** → Très fin → ~0,5 A  

---

# 🔥 4. Pourquoi un fil plus gros transporte plus de courant ?

Parce que :
1. Il a **moins de résistance**  
2. Il chauffe **moins à courant égal**  
3. Il peut **évacuer la chaleur** plus facilement  

Donc :  
➡️ **AWG plus petit = plus de courant possible**

---

# 🔄 5. Conversion rapide AWG → mm²

| AWG | mm² |
|------|-----|
| 30 | 0.05 |
| 28 | 0.08 |
| 26 | 0.13 |
| 24 | 0.20 |
| 22 | 0.33 |
| 20 | 0.52 |
| 18 | 0.82 |
| 16 | 1.31 |
| 14 | 2.08 |
| 12 | 3.31 |
| 10 | 5.26 |

---

# 🛠️ 6. Applications typiques selon AWG

- **AWG 40–32** : Micro-fils, capteurs très faibles signaux  
- **AWG 30–26** : Électronique, signaux, câbles USB, nappes  
- **AWG 24–20** : Alimentation basse puissance, moteurs RC  
- **AWG 18–14** : Voitures, LED puissantes, robotique  
- **AWG 12–6** : Forte puissance 12–48 V, batteries  
- **AWG 4–0** : Démarreurs, onduleurs, batteries solaires  
- **AWG 2/0 à 4/0** : Très haute intensité (100–300 A)

---

# 📌 7. Notes importantes

- L’AWG **ne dit pas tout sur le courant** :  
  l’isolation, la température et la longueur comptent aussi.  
- La chute de tension augmente avec la longueur.  
- Un câble multibrins chauffe moins qu’un monobrin à section égale.