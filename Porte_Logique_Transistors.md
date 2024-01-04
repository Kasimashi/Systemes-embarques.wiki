# Porte logique

## NOT

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/d9292b36-d027-44b7-baef-15bed6b46bfb)

En technologie NMOS
Si on envoie un 0 sur la grille du transistor, celui-ci s'ouvre et la sortie est reliée à la tension d'alimentation à travers la résistance. À l'inverse, quand on met un 1 sur la grille, le transistor se ferme et la sortie est reliée à la masse, donc mise à 0. Le résultat est bien un circuit inverseur.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/f0a4a48b-6e22-4780-b7a0-ba97ec561a4d)

Voici sa représentation en circuit PMOS

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/065d11f0-d23d-4666-b173-df5f529b97e0)


## NAND

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/8a2c8d1c-4251-4cdc-9bc0-d51e19ef3ecd)

En technologie NMOS : La porte NAND fonctionne sur un principe similaire au précédent, si ce n'est qu'il faut que les deux grilles soient à zéro pour obtenir une sortie à 1. Pour mettre la sortie à 0 quand seulement les deux transistors sont ouverts, il suffit de les mettre en série, comme dans le schéma ci-dessous. Le circuit obtenu est bien une porte NAND.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/92f98ac6-096b-4acf-abcf-c57a0dc633bf)

Voici sa représentation en circuit PMOS

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/b331573a-1478-46b9-9405-30a9a9474c4f)


## NOR

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/bb5d6a75-edf5-43aa-acc2-04decb9732f4)

En technologie NMOS : La porte NOR est similaire à la porte NON, si ce n'est qu'il y a maintenant deux transistors en parallèle. Si l'une des grilles est mise à 1, son transistor se fermera et la sortie sera mise à 0. Par contre, quand les deux entrées sont à 0, les transistors sont tous les deux ouverts, et la sortie est mise à 1. Le comportement obtenu est bien celui d'une porte NOR.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/810b00dd-68c1-4440-a66b-25e520191550)

Voici sa représentation en circuit PMOS

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/f67bc338-2139-4df7-b303-99fff39b4066)


## AND

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/b8b1296d-a8c3-4e2f-9478-82407391a5a8)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/0c42a7d1-07a2-4f0a-b73c-2d02da74b321)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/643112b3-a7c6-49fa-8c52-8b2791bba9cf)

## OR

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/a55488c6-2f59-42d1-8af7-77b0daba2ce3)

Voici sa représentation en circuit NMOS

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/5c354668-10ba-4887-8a3a-6feabc4e9558)

Voici sa représentation en circuit PMOS

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/96ac6850-b675-4f37-9153-c4ee7ab35e20)

## XOR

"L'un ou l'autre mais pas les deux"

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/01febbc0-5f41-4f16-b6b5-67dcd3138b04)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/c83460f6-b2e4-4553-92d3-c7bc7798386b)


## XNOR

"Les deux en même temps" 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/3f5d148e-8080-4a18-8314-81685404d3c5)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/abe2fc80-dcd7-4917-9450-dd386a8d6f0a)
