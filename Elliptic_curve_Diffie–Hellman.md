# Elliptic curve Diffie–Hellman

## Introduction

Cela sert à deux acteurs d'échanger une clef de façon sécurisé et est une méthode très utilisé aujourd'hui.

Pourquoi utiliser les courbes elliptiques dans la cryptographie?
C'est une méthode qui permet le calcul de clef qui utilise peu de mémoire et de ressources CPU.
Le facteur de différenciation clé entre l’ECC et RSA est la taille de la clé comparé à la force de chiffrement. Comme le montre le tableau ci-dessus, l’ECC peut fournir la même force de chiffrement qu’un système basé sur l’algorithme RSA, mais avec des clés beaucoup plus courtes.


![image](https://user-images.githubusercontent.com/62567511/218200346-18e2be94-9077-4174-8bef-88979554598a.png)


Une Courbe Elliptic est une courbe qui appartient à cet ensemble 

$E = \{{(x,y) | y^2 = x^3 +ax +b}\}$

avec $(a,b) \in K$ avec K soit $\mathbb{R}$ ou $\mathbb{C}$ ou $\mathbb{Q}$ ou $\mathbb{Z}/p\mathbb{Z}\$
et que $4a^3 + 27b^2 \neq  0$
(Dont le discriminant est différent de 0)

Voici pour des valeurs de (a,b) ce que cela donne graphiquement : 

![image](https://user-images.githubusercontent.com/62567511/218203014-31b344c8-ebd1-40a4-9e52-75e7073ce67a.png)

On remarque qu'il ne s'agit pas d'ellipses.

## Les groupes elliptiques

$y^2 mod(p) = (x^3 + ax + b) mod (p)$

On note : $E_p(a,b)$ l'ensemble des couples d'entiers (x,y) qui respecte l'équation ci dessus on parle de groupe elliptique.









