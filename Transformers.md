# Les Transformateurs

Les transformateurs permettent d'abaisser ou d'augmenter la tension alternative AC au sein d'un système d'électrique.
On trouve des transformateurs abaisseur et élévateur. On les trouves dans nos chargeurs de téléphone ou d'ordinateur portable.
Il s'agit de deux bobines de cuivre enroulé autour d'un noyau . Appelé "Spire"

<img height="300" alt="image" src="https://github.com/user-attachments/assets/80ce4a53-3bfc-47ec-93ff-39449a5ebdd0" />

Dans le cas où toutes les pertes et les fuites de flux sont négligées, le rapport du nombre de spires secondaires $N_{2}$ sur le nombre de spires primaires $N_{1}$ détermine totalement le rapport de transformation du transformateur, noté $m$.

$m = U_2/U_1 = N_{2}/N_{1}$

Exemple : un transformateur dont le primaire comporte 460 spires alimenté par une tension sinusoïdale de 230 V de tension efficace, le secondaire qui comporte 24 spires présentera à ses bornes une tension sinusoïdale dont la valeur efficace sera égale à 12 V.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/8f9a9782-d009-45a5-b8e7-4f46ddd8c3ea)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/14769076-8224-485a-a928-22e47d00e957)

# Transformateur d’isolation : à quoi ça sert ?

Un **transformateur d’isolation** est un transformateur conçu pour assurer une **isolation galvanique** entre deux circuits électriques, tout en permettant le transfert d’énergie.

## 🎯 Fonctions principales

### 🔌 1. Sécurité électrique
- Sépare électriquement le circuit secondaire du réseau.
- Réduit les risques d’électrocution.
- Limite les courts-circuits dangereux.
- Diminue les risques d’incendie en cas de défaut.

### ⚡ 2. Réduction des parasites et bruits électriques
- Filtre les perturbations du réseau.
- Protège les équipements sensibles (audio, vidéo, informatique, médical).

### 🛡️ 3. Protection des équipements
- Protège contre les surtensions.
- Supprime les boucles de masse (*ground loops*).
- Réduit les risques liés aux défauts de terre.

### 🧰 4. Sécurité lors de travaux et tests
- Utilisé sur les postes de travail des techniciens.
- Permet de manipuler des appareils alimentés au secteur avec moins de risques.

# Transformateur Flyback

Un **transformateur flyback** est un type de transformateur utilisé principalement dans les **alimentation à découpage** (SMPS) et les **convertisseurs DC-DC isolés**.  
Il stocke l’énergie dans son noyau magnétique pendant la phase de conduction du transistor de commutation, puis la restitue à la sortie lorsque le transistor se bloque.

## Caractéristiques clés
- **Isolation galvanique** entre entrée et sortie.  
- **Stockage d’énergie** dans le noyau magnétique.  
- **Fonctionnement en mode discontinu ou continu**.  
- **Utilisation courante :**
  - Chargeurs de téléphone
  - Alims de TV et moniteurs
  - Petits adaptateurs secteur

## Avantages
- Simple et économique.  
- Bon rendement à faible puissance.  
- Tension de sortie multiple possible.

## Inconvénients
- Bruit électromagnétique (EMI) élevé.  
- Moins efficace à haute puissance.


