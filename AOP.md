# Amplificateur

La tension de sortie a pour expréssion : Vs = A. ε ( A: représente l'amplification différentielle) .

L'Aop a deux modes de fonctionnement :

- Mode (ou régime)linéaire : on a forcément une contre-réaction négative ( liaison par composant ou un simple fil entre la sortie S et l'entrée E de l'AOP) , dans ce cas la tension ε sera négligée .

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/4f1979b5-83aa-4cf2-bacd-875f73bd548f)


- Mode( ou régime)non linéaire : il y a pas de contre réaction négative, dans ce cas l'AOP fonctionne en saturation. la sortie ne peut prendre que deux valeurs : +Vsat ou -Vsat, la tension ε ne peut être négligée.

## Montage suiveur

Lorsque les blocs fonctionnels ont des impédances d’entrée et de sortie qu’il n’est pas possible de modifier, pouvoir
insérer un étage supplémentaire dans la cascade ayant une impédance d’entrée quasiment infinie et une impédance de
sortie quasiment nulle devient très intéressant : c’est le rôle du montage suiveur à ALI. Comme sa fonction de transfert
vaut exactement 1, il ne modifie pas les signaux, mais il permet de réaliser l’adaptation d’impédance entre les deux
filtres qui, eux, ont un effet direct sur le signal.

![Mise en cascade de filtres et d’un montage suiveur](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/e78e09f8-4925-48ad-b2a9-1434104421b3)

Les deux filtres sont décrits par leur fonction de
transfert H.
Avec les notations de la figure 3, la mise en cascade des trois blocs est équivalente à un filtre de fonction de
transfert

$$H = S/E = S U / U E = H2 H1$$ .

Tout se passe donc comme si le filtre complet était composé des deux filtres 1 et 2 utilisés en sortie ouverte



