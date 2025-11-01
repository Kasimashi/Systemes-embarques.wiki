# Symboles

![img](https://github.com/user-attachments/assets/2bb10ee5-2e85-4e7c-a28c-c81eb98c8b17)

![img](https://github.com/user-attachments/assets/0bda1eb3-74c6-4001-90e9-fdfe6b2da232)

![img](https://github.com/user-attachments/assets/e0401bec-e5d8-49aa-b30f-2142fd81e1c3)


# Exemples

## INSTALLATION ÉLECTRIQUE D’UN LOCAL ARTISANAL 

![img](https://github.com/user-attachments/assets/cfd35265-c150-4f4b-92c8-2d489d66a816)

Quelques explications : 

Je pars du général vers le particulier, en expliquant les symboles, la fonction de chaque appareil, le dimensionnement des conducteurs et la logique de protection. Si tu veux ensuite que j’explique un point plus technique (calcul de calibre, choix type de DDR, ou câblage réel) dis-le et je développe.

1) Vue d’ensemble (flux d’énergie)

Arrivée / Disjoncteur de branchement : le schéma commence par l’arrivée depuis le fournisseur (compteur + disjoncteur de branchement). C’est l’organe général qui peut couper toute l’installation.

Tableau principal : juste après, on trouve le tableau principal qui regroupe des dispositifs différentiels (DDR) et des disjoncteurs de branchement vers des lignes/vers un tableau secondaire.

Lien vers tableau secondaire : le tableau secondaire est alimenté depuis le principal par un câble de puissance U1000 R2V 5 x 25 mm² (indiqué sur le schéma). Ce câble transporte les 3 phases + neutre + terre (5 conducteurs).

Tableau secondaire / distribution finale : dans le tableau secondaire se trouvent les disjoncteurs finaux qui alimentent les circuits (éclairage, prises, force motrice, blocs autonomes, etc.).

2) Protections visibles et logique

Dispositifs différentiels (DDR / RCD) : le schéma montre des blocs de différentiel en tête de plusieurs groupes :

Des DDR 30 mA pour les circuits prises et éclairage (protection des personnes).

Un ou plusieurs DDR 300 mA en tête d’un groupement (protection contre les incendies / fuite à la terre globales) — on voit des valeurs 300 mA marquées.

Les valeurs et le nombre exact de DDR sont dessinés en groupe (ex. “4 × 30/60 A” sur le schéma) : cela signifie plusieurs DDR en parallèle, chacun protégeant un groupe de circuits.

Disjoncteurs (MCB) : chaque circuit terminal est protégé par un disjoncteur calibré (10 A, 16 A, etc. visibles sur le schéma) ou un module magnétothermique correspondant à la section du câble et à l’usage.

Sélectivité : la répartition en plusieurs DDR et disjoncteurs vise à limiter la coupure au seul circuit défaillant (meilleure continuité d’exploitation).

3) Circuits et sections de câble (ce qui est lisible sur le schéma)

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

4) Symboles et éléments à connaître

Carré/rectangle avec bascule : disjoncteur unipolaire/ternaire.

Symbole en forme de demi-cercle avec une barre : interrupteur différentiel (DDR / RCD).

Symbole terre : liaison équipotentielle/terre.

Repères de sections : 1,5 mm², 2,5 mm², 4 mm² placés à côté des lignes indiquent la section des conducteurs de chaque circuit.

5) Pourquoi ces choix (raisonnement)

Éclairage en 1,5 mm² : suffit pour la puissance des circuits d’éclairage (limite thermique et chute de tension respectée si longueur correcte).

Prises en 2,5 mm² : permet des intensités plus élevées (16 A / 20 A) et convient aux outils et petits appareils d’atelier.

Moteurs en 4 mm² : moteurs demandent plus d’intensité ; on utilise une section supérieure pour éviter échauffement et chute de tension.

DDR 30 mA pour circuits utilisateur : protège les personnes contre les chocs électriques.

DDR 300 mA en tête d’un groupe : limite le risque d’incendie lié à des fuites à la terre importantes ; n’interrompt pas systématiquement les courts courants faibles (les petites fuites) — il sert de protection de premier niveau incendie.

6) Fonctionnement typique d’une panne

Si un appareil perd la phase vers la terre (fuite importante) sur un circuit protégé par DDR 30 mA, le DDR du groupe détecte la différence I₁ − I₂ > 30 mA et ouvre, coupant seulement les disjoncteurs en aval.

Si la fuite est répartie et n’atteint pas 30 mA sur chaque DDR mais qu’au total il y a une fuite importante, le DDR 300 mA de tête détectera et coupera (prévention incendie).

Le but : limiter la coupure au minimum nécessaire, protéger les personnes, puis protéger l’installation globalement.

7) Règles pratiques / recommandations (sécurité & conformité)

Respecter la norme applicable (en France typiquement NF C 15-100 pour locaux professionnels/artisanaux) : nombre minimum de circuits, calibres, DDR requis, facilité d’accès, etc.

Séparer circuits moteurs des circuits prises/éclairage pour éviter déclenchements intempestifs et garantir l’alimentation des postes critiques.

Choisir le type de DDR : pour circuits avec composants électroniques (variateurs, outillage à électronique), préférer DDR type A (voire B pour certaines machines) au lieu du simple type AC.

Protections moteurs : prévoir déclenchement thermique ou disjoncteur-moteur adapté (protection contre surcharge, court-circuit et blocage).

Marquage & schéma : étiqueter chaque disjoncteur sur le tableau et conserver le schéma à proximité pour maintenance.

Calage de calibres : vérifier coordination courbe-calibre (sélectivité) entre disjoncteurs pour maintenir la continuité d’exploitation.

Vérifier la chute de tension sur les longues distances (dimensionner les sections si longueurs importantes).

8) Points visibles sur ton image et interprétation rapide

On lit U1000 R2V 5 × 25 mm² : alimentation robuste vers tableau secondaire — c’est cohérent pour un local artisanal ayant plusieurs machines.

Sections visibles : 1,5 / 2,5 / 4 mm² bien réparties selon usage (éclairage / prises / moteurs).

Plusieurs DDR 30 mA protegent groupes de prises/éclairage ; on voit aussi un DDR 300 mA comme protection d’ensemble.

Présence de blocs autonomes et d’un circuit télécommande pour éclairage de sécurité (utile pour atelier où la sécurité incendie et évacuation est importante).