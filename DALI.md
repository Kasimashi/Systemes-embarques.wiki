# DALI (Digital Addressable Lighting Interface)

Dans le bâtiment, l’éclairage est reconnu pour avoir un impact conséquent sur l’environnement : dans le tertiaire, il peut représenter 30 à 40 % des consommations électriques

Pourtant, jusqu’à 60 % de ces consommations pourraient être économisées grâce à des technologies simples et économiques qui répondent aux contraintes de la gestion d'éclairage, en combinant la commande et le réglage de celui-ci en fonction de l’intensité de la lumière naturelle, de la présence de personnes, des horaires...

Le protocole DALI entre un contrôleur et des luminaires est une de ces technologies. Il permet une gestion optimale de l’éclairage par l'intermédiaire d'un bus appelé ligne DALI. L’allumage, l’extinction et la variation de l’éclairage sont commandés via cette ligne

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/9bc752ed-b563-4546-a3a8-9de2e063fe79)

DALI (Digital Addressable Lighting Interface) est un protocole ouvert et standard (IEC 62386) développé et soutenu par différents constructeurs(PHILIPS LIGHTING, SANDER , SCEMTEC, etc ...) de ballasts électroniques, qui permet de gérer une installation d'éclairage par l'intermédiaire d'un bus de communication à deux fils.

L'association [DALIAG](http://www.dali-ag.org/) (Digital Addressable Lighting Interface Activity Group) est chargée de la promotion et de la coordination des activités. Maintenant il s'agit de de [DALI Alliance](https://www.dali-alliance.org/) 
La norme DALI garantit l'interchangeabilité des produits des différents constructeurs

La technologie numérique utilisée par DALI permet :

- de contrôler individuellement 64 luminaires adressables, pouvant être regroupés pour constituer jusqu’à 16 groupes
- de commander précisément l’intensité lumineuse (gradation de 0,1% à 100% du flux lumineux par courbe logarithmique)
- de mémoriser 16 ambiances d’éclairement (scénarios de commande et de gestion)
- de connaître l’état de l’installation : remontées individuelles d’état des lampes

## Exemple
La salle de réunion ci-dessous est divisée en 4 groupes fonctionnels de luminaires

![image](https://sitelec.org/cours/abati/dali/images/anim_salle.gif)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/aa5b0c4c-92d7-4c53-901f-b934d3ce6565)

Suivant la fonction de la salle à un instant donné, un ou plusieurs groupes de lampes sont mis en service

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/9bb54807-fa1c-47d2-a3f7-361504b75755)

Le système DALI permet, par l'intermédiaire d'un contrôleur, la mise en marche, l'arrêt, le réglage du niveau d'éclairement, le traitement des défauts éventuels...

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/e5c7a9da-f5c3-4be3-8b75-83bea0cef608)

## Cablâge

Le câblage peut se faire suivant une topologie de type bus ou de type étoile ou de type mixte (association des deux types).

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/5ba3568f-b612-4c5b-acf0-563df9406ee2)

Le système DALI ne nécessite pas de conducteurs spéciaux

Dans l'exemple ci-contre, on utilise un câble classique 5G1,5
- phase(L), neutre(N) et terre(PE), pour le circuit de puissance
- 2 conducteurs (noirs), pour le bus de commande

La chute de tension maximale entre un contrôleur DALI et le ballast le plus éloigné ne doit pas dépasser 2V

La tension du bus DALI est continue, de l'ordre de 16 V
La polarité est indifférente lors du raccordement (limitation des erreurs de câblage)

La section minimale des câbles à utiliser dépend de la longueur du réseau

Avec une section de câble de 2,5 mm², il est possible d'atteindre une longueur de 300*2,5/1,5 = 500 mètres

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/a19c50a1-d3f1-495a-a40e-a660e0ca22b9)

Le système DALI peut être couplé à un bus de terrain du type EIB ou LonWorks

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/cb313dfe-7720-41f1-893e-32350dbb4f16)

Les échanges d'informations entre DALI et le système de GTB (LON ou [EIB-KNX](https://sitelec.org/cours/abati/eib/eib.htm)) sont du type :
- Marche/Arrêt/Plus/Moins
- Numéro de scénario
- Occupé/Libre
- Niveau d'éclairement
- Etat du composant
Il y a 3 niveaux d'adressage:
- Broadcast qui concerne tous les composants
- Groupe qui concerne les composants d'un même groupe
- Composant qui concerne un composant précis

## Le BALLAST

Le ballast permet de fournir la haute tension
 nécessaire à l'amorçage du tube fluorescent
 puis de limiter la tension lorsque le tube est allumé
 Le ballast-ferromagnétique est progressivement
 remplacé par le ballast électronique
 qui fonctionne à une fréquence de l'ordre de 20 kHz
 et qui assure un meilleur rendement de l'ensemble tube-ballast
 Le ballast électronique peut disposer
 d'une ligne DALI comme dans l'exemple ci-dessous.

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/92822a29-6daa-4d1c-9d8d-675873076b0b)

Les ballasts sauvegardent dans leur propre mémoire les adresses, les groupes et les scènes

Ex: Circuit d'un ballast (AN 809)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/a8b122d6-2c1b-40a9-95ab-4e6b05e31b89)

Ex: Diagramme de fonctionnement d'un ballast (AN809)

![image](https://github.com/Kasimashi/Systemes-embarques/assets/62567511/dadd3bfe-17f7-49f4-83e8-dd0253b95eb2)

## References

- https://www.dali-alliance.org/dali/standards.html
- https://www.dali-alliance.org/downloads/

