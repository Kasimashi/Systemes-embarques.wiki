# Les inducteurs

Caractérisé par son inductance (Notée **L**) et exprimé en **Henry**: une bobine est un composant électronique très courant **qui permet de ralentir la mise en place du courant dans le circuit** et que l'on retrouve souvent sous cette forme physique : Elle peuvent être également sous une enveloppe pour protéger les autres composants du champs magnétique. 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/3dcf1b68-aa57-4835-a8fc-73ea7de3797c)

Comme le formule l'indique elle s'oppose à la variation de courant.  **Donc une bobine n’a un rôle qu’en régime variable, pas en régime permanent.**

$U= L \times \dfrac{di}{dt}$

## Bobine soumis à un échelon de tension. 

Imaginons qu'un circuit RL est soumis à un échelon de tension E à $t=0$

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/33598c4c-5805-4ded-b7b9-02d873e06f32)

Sur le circuit suivant on peux donc écrire : 
$E = U_L + U_R$

$E = L \frac{di}{dt} + Ri$

$\frac{E}{L} = \frac{di}{dt} + \frac{R}{L}i$

Cette équation est une équation différentielle du 1er degrès avec second membre qu'il nous faudra résoudre : 
Sa solution s'écrit : 

$i(t) = \frac{E}{R} (1 - \exp(\frac{-t}{L/R}))$

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/8084e7fc-e555-43a0-aa2e-d2c12dfca8c9)

