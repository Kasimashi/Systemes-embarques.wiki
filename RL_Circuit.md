# Le circuit RL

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

![image](https://github.com/user-attachments/assets/36f392f4-fca9-42ad-b57f-fecd9d365913)


