# KiCaD

# 🧠 Les couches dans KiCad

Dans KiCad, chaque **couche** (*layer*) du PCB a une fonction spécifique : certaines représentent des **couches physiques réelles** (cuivre, masque, sérigraphie…), d’autres servent à la **documentation**, aux **annotations** ou à la **fabrication mécanique**.

---

## 🧱 1. Couches principales du PCB (physiques)

### 🔹 `F.Cu` / `B.Cu`
- **Front Copper** / **Back Copper**
- Couches **de cuivre** : contiennent les pistes électriques, pastilles, plans de masse, etc.  
- `F.Cu` → face avant  
  `B.Cu` → face arrière  
- Si le PCB est multicouche : tu verras aussi `In1.Cu`, `In2.Cu`, etc.

---

### 🔹 `F.Mask` / `B.Mask`
- **Solder Mask** : vernis isolant qui recouvre le cuivre.  
- Laisse des ouvertures pour permettre la soudure sur les pads.  
- Donne la **couleur** du PCB (vert, bleu, noir, rouge…).  
- `F.Mask` → face avant  
  `B.Mask` → face arrière

---

### 🔹 `F.Silkscreen` / `B.Silkscreen`
- **Sérigraphie** : texte et symboles imprimés sur le PCB.  
- Sert à repérer les composants, leurs valeurs, orientations, repères, etc.  
- `F.Silkscreen` → sérigraphie avant  
  `B.Silkscreen` → sérigraphie arrière

---

### 🔹 `F.Paste` / `B.Paste`
- **Pâte à braser (Solder Paste)** : utilisée pour créer les pochoirs de dépôt de pâte à braser.  
- Sert au **montage en surface (SMT)**.  
- Indique les zones où la pâte sera déposée avant la soudure.

---

### 🔹 `F.Adhesive` / `B.Adhesive`
- Couches pour la **colle adhésive** (ancienne méthode de fixation SMT).  
- Rarement utilisées aujourd’hui.

---

## ✏️ 2. Couches de dessin et de documentation

### 🔹 `User.Drawings`
- Couches **de dessin libre** : annotations, schémas mécaniques, repères de conception.  
- Non destinées à la fabrication.

---

### 🔹 `User.Comments`
- Couches de **commentaires internes** visibles uniquement dans KiCad.  
- Utiles pour les notes de conception.

---

### 🔹 `User.Eco1` / `User.Eco2`
- Anciennement des **couches mécaniques**.  
- Utilisées pour des échanges d’informations entre outils (dessin, placement, fabrication).  
- ECO = *Engineering Change Order*.

---

## ✂️ 3. Couches mécaniques

### 🔹 `Edge.Cuts`
- Définit le **contour de la carte** (bords physiques du PCB).  
- Indispensable pour la **fabrication**.  
- Utilisée pour la **découpe** du PCB.

---

### 🔹 `Margin`
- Définit une **marge de sécurité** ou **zone interdite** autour de la carte.  
- Non physique, purement indicative.

---

## 📐 4. Couches d’aide à la conception

### 🔹 `F.Courtyard` / `B.Courtyard`
- Délimite la **zone d’encombrement** des composants.  
- Utilisée pour vérifier les **espacements** (règles DRC).  

---

### 🔹 `F.Fab` / `B.Fab`
- Plans de **fabrication** : contours, orientations et références des composants.  
- Sert à la **documentation d’assemblage** et à la **production**.

---

## ⚙️ 5. Couches personnalisées

### 🔹 `User.1` à `User.4`
- Couches **libres** à usage personnel.  
- Tu peux les utiliser pour :
  - Des plans mécaniques,
  - Des guides d’assemblage,
  - Des variantes de routage,
  - Des repères internes.

---

## 🧠 6. Tableau récapitulatif

| Catégorie | Exemples | Fonction principale |
|------------|-----------|--------------------|
| **Cuivre** | F.Cu / B.Cu | Pistes et plans électriques |
| **Soudure & pâte** | F.Mask / B.Mask / F.Paste / B.Paste | Définition de la soudure |
| **Sérigraphie** | F.Silkscreen / B.Silkscreen | Marquage visuel |
| **Documentation** | F.Fab / B.Fab / User.Drawings | Infos d’assemblage et fabrication |
| **Mécanique** | Edge.Cuts / Margin / Courtyard | Découpe, zones et dimensions |
| **Divers & perso** | User.1–4 / Eco1–2 | Notes ou couches techniques |

---

## 💡 En résumé

Les couches de KiCad permettent de :
- Définir la **géométrie physique** du PCB,  
- Gérer les **connexions électriques** et **zones de soudure**,  
- Ajouter de la **documentation** et des **repères visuels**,  
- Fournir toutes les informations nécessaires à la **fabrication**.

---

