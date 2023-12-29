# Les régulateurs de tension

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/e5342eb2-8000-499c-8a96-ff11e1c26d90)

Ils permettent d'assurer que le circuit en aval est bien alimenté en une tension particulière aussi stable que possible. Il permettent en autre aussi de protéger les circuits. 

Ils sont caractérisés par : 
- Une plage de tension en entrée (7-35V DC)
- Une tension de sortie (5V DC)
- Une intensité max en sortie (1.5A)

Exemple du LM7805 : 

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/b9fb4c0e-63f2-41f8-9532-d93104694333)
Cf : 
 https://www.sparkfun.com/datasheets/Components/LM7805.pdf

## Nomenclature

- LM = préfixe utilisé par le fabricant. Il peut aussi s'agir de uA, ou MC (LM7812, MC7812, uA7812 - parfois pas de préfixe mais une lettre en plein milieu, comme 78M12 ou 78L12)
- 78 = signifie qu'il s'agit d'un régulateur positif
- 79 = signifie qu'il s'agit d'un régulateur négatif
- xx = tension de sortie fixe (valeur entière sur deux chiffres, par exemple 05 pour 5 V)
Valeurs courantes disponibles : 5 V, 6 V, 9 V, 10 V, 12 V, 15 V, 18 V, 24 V (certaines de ces valeurs étaient moins courantes par le passé qu'elles ne le sont maintenant).

Sachant cela, vous devriez être en mesure de me dire à quoi correspondent les régulateurs marqués LM7812 et uA7915

Attention il existe d'autres type de régulateur dit programmable qui ne respecte pas ce dernier point !

## Pinout

Il faut pour cela se référencer au datasheet du composant 
Mais on distingue 3 pattes qui correspondent à : 
- Vin : Pour l'entrée du signal non régulé.
- Vout : Pour la sortie du signal régulé
- GND : Pour la masse

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/3cbc8ce2-94dd-489b-b283-c22296f765e4)


