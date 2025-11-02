# Symboles

![img](https://github.com/user-attachments/assets/2bb10ee5-2e85-4e7c-a28c-c81eb98c8b17)

![img](https://github.com/user-attachments/assets/0bda1eb3-74c6-4001-90e9-fdfe6b2da232)

![img](https://github.com/user-attachments/assets/e0401bec-e5d8-49aa-b30f-2142fd81e1c3)

# ⚙️ Les Fonctions de Coupure et de Protection Électrique

---

## 🔹 1. Fonction **Disjoncteur**

### 🔸 Définition
Le **disjoncteur** est un appareil qui **interrompt automatiquement** le courant en cas de :
- **Surcharge** (courant trop élevé trop longtemps),
- **Court-circuit** (courant très fort instantané),
- Et parfois de **défaut d’isolement** (avec déclencheur différentiel intégré).

Il peut aussi être **actionné manuellement** pour couper le circuit.

### 🔸 Fonctions assurées
| Fonction | Présente ? | Description |
|-----------|-------------|-------------|
| Coupure manuelle | ✅ | Permet d’ouvrir ou fermer un circuit manuellement |
| Sectionnement | ✅ | Assure une isolation visible et sûre du circuit |
| Protection contre les surintensités | ✅ | Contre surcharge et court-circuit |
| Déclenchement automatique | ✅ | Interrompt seul le courant en cas de défaut |

### 🔸 Exemple
- Disjoncteur de branchement EDF (500 mA)  
- Disjoncteurs divisionnaires 10 A, 16 A, 20 A dans le tableau électrique  

---

## 🔹 2. Fonction **Sectionneur**

### 🔸 Définition
Le **sectionneur** est un **appareil de coupure manuelle à vide**.  
Il ne protège pas le circuit et **ne doit pas être manœuvré sous charge**.  
Sa fonction principale est d’assurer un **isolement visible** pour intervenir en sécurité.

### 🔸 Fonctions assurées
| Fonction | Présente ? | Description |
|-----------|-------------|-------------|
| Coupure manuelle | ✅ (à vide uniquement) | Sert à isoler le circuit avant intervention |
| Sectionnement | ✅ | Assure une séparation physique du circuit |
| Protection contre surintensité | ❌ | Ne protège pas |
| Déclenchement automatique | ❌ | Ne déclenche jamais seul |

### 🔸 Exemple
- Sectionneur à couteaux en tête de tableau industriel  
- Interrupteur rotatif général sans déclencheur  

---

## 🔹 3. Fonction **Interrupteur-sectionneur**

### 🔸 Définition
L’**interrupteur-sectionneur** combine deux fonctions :
- **Interrupteur** → peut couper en charge normale,  
- **Sectionneur** → assure une isolation sûre du circuit.

Il **ne protège pas** contre les surintensités, mais il permet une **coupure locale** sécurisée.

### 🔸 Fonctions assurées
| Fonction | Présente ? | Description |
|-----------|-------------|-------------|
| Coupure manuelle | ✅ | Peut couper un circuit en charge normale |
| Sectionnement | ✅ | Assure une séparation physique sûre |
| Protection contre surintensité | ❌ | Aucune protection intégrée |
| Déclenchement automatique | ❌ | Ne réagit pas seul aux défauts |

### 🔸 Exemple
- Interrupteur-sectionneur de commande d’un tableau secondaire  
- Commande de moteur ou d’un poste de travail  

---

## 🔹 4. Fonction **Déclenchement automatique**

### 🔸 Définition
Le **déclenchement automatique** est la capacité d’un appareil à **interrompre seul le courant** en cas de défaut.

C’est une fonction présente dans :
- Les **disjoncteurs** (thermique + magnétique),
- Les **dispositifs différentiels** (détection de fuite à la terre).

### 🔸 Types de déclenchement
| Type de déclenchement | Appareil concerné | Principe |
|------------------------|-------------------|-----------|
| **Thermique** | Disjoncteur | Bilame se déforme sous la chaleur (surcharge) |
| **Magnétique** | Disjoncteur | Électro-aimant déclenche instantanément (court-circuit) |
| **Différentiel** | DDR / Disjoncteur différentiel | Détecte un déséquilibre phase/neutre (fuite à la terre) |

---

## 🧠 5. Tableau comparatif des fonctions

| Appareil / Fonction | Coupure manuelle | Sectionnement | Protection surintensité | Déclenchement automatique | Usage typique |
|----------------------|------------------|----------------|--------------------------|-----------------------------|----------------|
| **Sectionneur** | ✅ (à vide) | ✅ | ❌ | ❌ | Isolement, consignation |
| **Interrupteur-sectionneur** | ✅ | ✅ | ❌ | ❌ | Commande moteur / tableau |
| **Disjoncteur** | ✅ | ✅ | ✅ | ✅ | Protection de circuit |
| **Disjoncteur différentiel** | ✅ | ✅ | ✅ | ✅ (fuite à la terre) | Protection complète |

---

## ⚡ 6. Schéma logique d’utilisation

```text
[Alimentation]
     │
     ▼
 [Sectionneur général]   ← Coupe l’installation pour maintenance
     │
     ▼
 [Disjoncteur principal] ← Protège contre surcharge et court-circuit
     │
     ▼
 [Interrupteur-sectionneur] ← Commande locale ou sous-tableau
     │
     ▼
 [Disjoncteurs divisionnaires] ← Protègent les circuits terminaux
```

# Exemples

## INSTALLATION ÉLECTRIQUE D’UN LOCAL ARTISANAL 

![img](https://github.com/user-attachments/assets/cfd35265-c150-4f4b-92c8-2d489d66a816)

Quelques explications : 

Je pars du général vers le particulier, en expliquant les symboles, la fonction de chaque appareil, le dimensionnement des conducteurs et la logique de protection. Si tu veux ensuite que j’explique un point plus technique (calcul de calibre, choix type de DDR, ou câblage réel) dis-le et je développe.

### 1) Vue d’ensemble (flux d’énergie)

Arrivée / Disjoncteur de branchement : le schéma commence par l’arrivée depuis le fournisseur (compteur + disjoncteur de branchement). C’est l’organe général qui peut couper toute l’installation.

Tableau principal : juste après, on trouve le tableau principal qui regroupe des dispositifs différentiels (DDR) et des disjoncteurs de branchement vers des lignes/vers un tableau secondaire.

Lien vers tableau secondaire : le tableau secondaire est alimenté depuis le principal par un câble de puissance U1000 R2V 5 x 25 mm² (indiqué sur le schéma). Ce câble transporte les 3 phases + neutre + terre (5 conducteurs).

Tableau secondaire / distribution finale : dans le tableau secondaire se trouvent les disjoncteurs finaux qui alimentent les circuits (éclairage, prises, force motrice, blocs autonomes, etc.).

### 2) Protections visibles et logique

Dispositifs différentiels (DDR / RCD) : le schéma montre des blocs de différentiel en tête de plusieurs groupes :

Des DDR 30 mA pour les circuits prises et éclairage (protection des personnes).

Un ou plusieurs DDR 300 mA en tête d’un groupement (protection contre les incendies / fuite à la terre globales) — on voit des valeurs 300 mA marquées.

Les valeurs et le nombre exact de DDR sont dessinés en groupe (ex. “4 × 30/60 A” sur le schéma) : cela signifie plusieurs DDR en parallèle, chacun protégeant un groupe de circuits.

Disjoncteurs (MCB) : chaque circuit terminal est protégé par un disjoncteur calibré (10 A, 16 A, etc. visibles sur le schéma) ou un module magnétothermique correspondant à la section du câble et à l’usage.

Sélectivité : la répartition en plusieurs DDR et disjoncteurs vise à limiter la coupure au seul circuit défaillant (meilleure continuité d’exploitation).

### 3) Circuits et sections de câble (ce qui est lisible sur le schéma)

Le schéma représente plusieurs types de circuits avec leurs sections de conducteurs habituellement employées :

Éclairage

Conducteur : 1,5 mm² (symbolisé pour plusieurs circuits d’éclairage atelier / bureaux).

Protection : disjoncteur 10 A (ou 16 A selon la configuration), et généralement protégé par un DDR 30 mA si c’est un circuit localisé.

Prises (socles prises)

Conducteur : 2,5 mm² (ligne de prises « socles »).

Protection : disjoncteur 16 A (ou 20 A selon le pays et la norme) ; sur le schéma, plusieurs circuits de prises alimentés et protégés par DDR 30 mA.

Force motrice (moteurs / machines)

Conducteur : 4 mm² (sur le schéma, les circuits moteurs sont en 4 mm²).

Protection : disjoncteurs adaptés (courbes et calibres supérieurs) ; parfois protections spécifiques moteurs (disjoncteur moteur, relais thermique) non détaillées mais à prévoir.

Blocs autonomes / éclairage de sécurité

Symboles de blocs autonomes et d’un circuit « télécommande éclairage sécurité ».

Sections souvent en 1,5 mm² ou selon charge du bloc ; protégés par DDR/MCB dédiés.

Câble principal entre tableaux

U1000 R2V 5 × 25 mm² : câble de forte section pour alimenter le tableau secondaire — dimensionné pour la puissance globale et la chute de tension acceptable.

### 4) Symboles et éléments à connaître

Carré/rectangle avec bascule : disjoncteur unipolaire/ternaire.

Symbole en forme de demi-cercle avec une barre : interrupteur différentiel (DDR / RCD).

Symbole terre : liaison équipotentielle/terre.

Repères de sections : 1,5 mm², 2,5 mm², 4 mm² placés à côté des lignes indiquent la section des conducteurs de chaque circuit.

### 5) Pourquoi ces choix (raisonnement)

Éclairage en 1,5 mm² : suffit pour la puissance des circuits d’éclairage (limite thermique et chute de tension respectée si longueur correcte).

Prises en 2,5 mm² : permet des intensités plus élevées (16 A / 20 A) et convient aux outils et petits appareils d’atelier.

Moteurs en 4 mm² : moteurs demandent plus d’intensité ; on utilise une section supérieure pour éviter échauffement et chute de tension.

DDR 30 mA pour circuits utilisateur : protège les personnes contre les chocs électriques.

DDR 300 mA en tête d’un groupe : limite le risque d’incendie lié à des fuites à la terre importantes ; n’interrompt pas systématiquement les courts courants faibles (les petites fuites) — il sert de protection de premier niveau incendie.

### 6) Fonctionnement typique d’une panne

Si un appareil perd la phase vers la terre (fuite importante) sur un circuit protégé par DDR 30 mA, le DDR du groupe détecte la différence I₁ − I₂ > 30 mA et ouvre, coupant seulement les disjoncteurs en aval.

Si la fuite est répartie et n’atteint pas 30 mA sur chaque DDR mais qu’au total il y a une fuite importante, le DDR 300 mA de tête détectera et coupera (prévention incendie).

Le but : limiter la coupure au minimum nécessaire, protéger les personnes, puis protéger l’installation globalement.

### 7) Règles pratiques / recommandations (sécurité & conformité)

Respecter la norme applicable (en France typiquement NF C 15-100 pour locaux professionnels/artisanaux) : nombre minimum de circuits, calibres, DDR requis, facilité d’accès, etc.

Séparer circuits moteurs des circuits prises/éclairage pour éviter déclenchements intempestifs et garantir l’alimentation des postes critiques.

Choisir le type de DDR : pour circuits avec composants électroniques (variateurs, outillage à électronique), préférer DDR type A (voire B pour certaines machines) au lieu du simple type AC.

Protections moteurs : prévoir déclenchement thermique ou disjoncteur-moteur adapté (protection contre surcharge, court-circuit et blocage).

Marquage & schéma : étiqueter chaque disjoncteur sur le tableau et conserver le schéma à proximité pour maintenance.

Calage de calibres : vérifier coordination courbe-calibre (sélectivité) entre disjoncteurs pour maintenir la continuité d’exploitation.

Vérifier la chute de tension sur les longues distances (dimensionner les sections si longueurs importantes).

### 8) Points visibles sur ton image et interprétation rapide

On lit U1000 R2V 5 × 25 mm² : alimentation robuste vers tableau secondaire — c’est cohérent pour un local artisanal ayant plusieurs machines.

Sections visibles : 1,5 / 2,5 / 4 mm² bien réparties selon usage (éclairage / prises / moteurs).

Plusieurs DDR 30 mA protegent groupes de prises/éclairage ; on voit aussi un DDR 300 mA comme protection d’ensemble.

Présence de blocs autonomes et d’un circuit télécommande pour éclairage de sécurité (utile pour atelier où la sécurité incendie et évacuation est importante).

## INSTALLATION ÉLECTRIQUE D’UN LOCAL COMMERCIAL

![img](https://github.com/user-attachments/assets/48483802-6247-43a0-ba87-beb1b9005e6a)

Ce plan est un exemple de schéma d’installation électrique pour un local commercial (type boutique).
Je vais te le décrire pas à pas : la logique générale, les protections, les circuits, les sections, et la signification des symboles.

### ⚙️ 1. Vue d’ensemble du schéma

C’est un tableau électrique principal d’une petite installation commerciale :
on y retrouve l’alimentation générale, la protection différentielle de tête, et une série de circuits terminaux (éclairage, prises, alarme, blocs autonomes, etc.).

Alimentation générale :

En haut du schéma :
Disjoncteur de branchement 2 × 15/45 A, réglé pour une intensité nominale de 30 A, avec une protection différentielle 500 mA intégrée.
→ C’est l’appareil de coupure et de protection principal fourni par le distributeur d’électricité (ENEDIS en France).

Câblage principal :

Après le disjoncteur, l’installation interne débute avec des conducteurs de section 16 mm² (entre l’appareil de branchement et le bornier du tableau).
→ Cette section est adaptée à un courant de 30–45 A environ, suivant la longueur du câble.

### ⚡ 2. Protections et organisation du tableau

On distingue :

Les disjoncteurs divisionnaires (5 A, 10 A, 16 A) qui protègent chaque circuit.

Les interrupteurs différentiels 30 mA pour la protection des personnes, groupant plusieurs circuits.

Des circuits spécifiques BT/TBTS (basse tension / très basse tension) pour sécurité.

### 🧩 3. Détail des circuits un par un
🔸 Circuit 1 : Alarme vol/incendie

Section : 1,5 mm²

Protection : disjoncteur 5 A

Type de tension : BT/TBTS (Très Basse Tension de Sécurité, Classe II)

Rôle : alimentation du système d’alarme anti-intrusion ou incendie.
→ Circuit à faible puissance, protégé à faible calibre pour éviter tout risque de surintensité sur les fils fins.

🔸 Circuits 2 et 3 : Éclairage boutique

Section : 1,5 mm²

Protection : disjoncteur 10 A

Rôle : éclairage général de la boutique (peut être réparti sur plusieurs zones).

Ces deux circuits sont protégés par un interrupteur différentiel 30 mA (protection des personnes).

🔸 Circuit 4 : Blocs autonomes

Section : 1,5 mm²

Protection : 10 A

Rôle : alimentation des blocs autonomes d’éclairage de sécurité (BAES), qui doivent rester alimentés en permanence.

Associé à un circuit télécommande blocs (prochain circuit).

🔸 Circuit 5 : Télécommande blocs

Section : 1,5 mm²

Protection : 5 A

Rôle : commande centralisée de mise en test / extinction des blocs de secours.

Protégé par le même DDR 30 mA que les circuits éclairage / blocs.

🔸 Circuits 6, 7, 8 : Socles de prises (PC)

Section : 2,5 mm²

Protection : disjoncteurs 16 A

Rôle : alimentation des prises de courant à l’intérieur et à l’extérieur de la boutique.

Circuit 6 : socles PC boutique

Circuit 7 : socles PC extérieur

Circuit 8 : socles PC boutique (autre zone)

Protégés par un différentiel 30 mA, car ce sont des circuits accessibles au public et au personnel.

🔸 Circuit 9 : Éclairage vitrine

Section : 1,5 mm²

Protection : disjoncteur 10 A

Rôle : projecteurs ou bandeaux lumineux de la vitrine.

Protégé par un DDR 30 mA (celui visible sur le schéma).

🔸 Circuit 10 : Éclairage réserve

Section : 1,5 mm²

Protection : 10 A

Rôle : éclairage de la pièce annexe (réserve, stockage).

🔸 Circuit 11 : Socles PC réserve

Section : 2,5 mm²

Protection : 16 A

Rôle : prises de courant dans la réserve.

🔸 Circuit 12 : Libre

Réservé pour ajout futur.

🔸 Circuit 13 : Éclairage extérieur

Section : 1,5 mm²

Protection : 10 A

Rôle : lampes extérieures, enseigne, etc.

Ce circuit passe par un bouton d’arrêt d’urgence 2 × 10 A sur la façade (obligation de sécurité).

Le symbole “BT/HT” indique ici un circuit de commande de faible tension associé à des projecteurs ou spots.

### 🛡️ 4. Dispositifs différentiels

On voit plusieurs symboles marqués 30 mA.
Ces interrupteurs différentiels (DDR) protègent chacun plusieurs circuits :

1er DDR : circuits éclairage + blocs + télécommande.

2e DDR : circuits de prises (intérieur / extérieur).

3e DDR : circuits de la réserve et extérieur.

Chaque DDR :

Sensibilité : 30 mA → protection des personnes.

Calibre nominal : 25 A ou 40 A selon la puissance des circuits associés.
### 🔌 5. Sections et calibres (résumé)

| Type de circuit | Section | Disjoncteur | Différentiel |
|------------------|----------|--------------|---------------|
| Alarme, télécommande blocs | 1,5 mm² | 5 A | 30 mA |
| Éclairage (boutique, réserve, vitrine, extérieur) | 1,5 mm² | 10 A | 30 mA |
| Prises (boutique, extérieur, réserve) | 2,5 mm² | 16 A | 30 mA |
| Blocs autonomes | 1,5 mm² | 10 A | 30 mA |
| Arrêt d’urgence | 2 × 10 A | - | - |
| Liaison tableau principal / branchement | 16 mm² | 30 A (disjoncteur de branchement) | 500 mA |

---

### 🧯 6. Particularités de sécurité (local commercial)

- **Arrêt d’urgence sur façade** : coupe les circuits dangereux en cas d’incendie ou d’intervention pompier.  
- **Blocs autonomes d’éclairage de sécurité** : indispensables pour évacuer en cas de coupure.  
- **DDR 30 mA** sur tout circuit accessible au public.  
- **TBTS (Très Basse Tension de Sécurité)** pour les systèmes d’alarme et de commande (moins de 50 V).  
- **Différentiel de tête 500 mA (disjoncteur de branchement)** : protection incendie et défaut global.

---

### 🧠 7. En résumé (vue synthétique)

| Élément | Rôle |
|----------|------|
| Disjoncteur de branchement 2×15/45 A – 500 mA | Coupure générale et protection incendie |
| Tableau principal | Regroupe tous les circuits de la boutique |
| DDR 30 mA | Protège les personnes contre les contacts indirects |
| Disjoncteurs 5A / 10A / 16A | Protègent chaque ligne selon la charge et la section |
| Circuits d’éclairage et blocs autonomes | Sécurité et confort visuel |
| Circuits de prises | Alimentation outillage et appareils |
| Arrêt d’urgence | Couper rapidement l’alimentation en façade |
| TBTS / BT | Circuits de commande basse tension sécurisée |
