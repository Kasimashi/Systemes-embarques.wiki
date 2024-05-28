# IRDA

(TO BE COMPLETED ref : https://www.vishay.com/docs/82513/physicallayer.pdf)

IrDA est l'abréviation de l'Infrared Data Association, une organisation à but non lucratif chargée d'établir des normes en matière d'ordinateurs série IR.
Connexions. Ce qui suit est un extrait original du site Web de l'IrDA (www.irda.org).

## Sommaire

L'IrDA a été créée en 1993 pour définir et prendre en charge les normes matérielles et logicielles créant des liaisons de communication infrarouge.
La charte de l’association est de créer une norme d’interconnexion de données série interopérable, à faible coût et à faible consommation, semi-duplex.
qui prend en charge un modèle utilisateur point à point adaptable à une large gamme d'applications et d'appareils. Normes IrDA
prennent en charge une large gamme d’appareils informatiques, de communication et grand public. D'envergure internationale, l'IrDA est une organisation à but non lucratif
société dont le siège est à Walnut Creek, en Californie, et dirigée par un conseil d'administration qui représente les membres votants
mondial. En tant qu'association leader en matière de normes de haute technologie, l'IrDA s'engage à développer et à promouvoir l'infrarouge
normes pour les marchés du matériel, des logiciels, des systèmes, des composants, des périphériques, des communications et des consommateurs

## Industrie

Les communications infrarouges (IR) sont basées sur une technologie similaire à celle des appareils de télécommande tels que les téléviseurs et
télécommandes de divertissement utilisées dans la plupart des foyers aujourd'hui. IR offre un moyen de connexion pratique, peu coûteux et fiable
appareils sans utiliser de câbles.
Il existe peu de contraintes réglementaires américaines, européennes ou internationales.
Les fabricants peuvent expédier des produits compatibles IrDA dans le monde entier sans aucune contrainte, et les dispositifs fonctionnels IrDA peuvent être utilisés par
les voyageurs internationaux où qu'ils se trouvent et les problèmes d'interférence sont minimes.
Des normes pour les communications IR ont été élaborées par l'IrDA. En septembre 1993, l'IrDA a déterminé les bases du IrDA SIR
normes de liaison de données. En juin 1994, l'IrDA a publié les normes IrDA qui incluent la spécification de liaison infrarouge série (SIR), lien
spécification du protocole d'accès (IrLAP) et spécification du protocole de gestion de liaison (IrLMP). IrDA a publié des extensions à SIR
standard comprenant 4 Mbit/s en octobre 1995. La spécification de la norme IrDA a été étendue pour inclure le haut débit
extensions de 1,152 Mbit/s et 4,0 Mbit/s.
L'IrDA est la réponse par laquelle de nombreux segments de l'industrie se sont engagés à saisir l'opportunité d'un
norme générale fournissant des liaisons de données non interférentes et interopérables.

## Le standard

La norme actuelle de couche physique IrDA est la version 1.4 et inclut toutes les modifications et extensions jusqu'à VFIR avec 16 Mbit/s. Version
1.4 a remplacé la version 1.3 qui est obsolète comme le sont toutes les anciennes versions de 1.0 à 1.2. Se référer à ces versions peut actuellement
décrire uniquement les étapes historiques du développement de l’IrDA.
Les extensions à haut débit mentionnées FIR, VFIR au-delà de 115,2 kbit/s ne seront pas abordées dans la suite, car elles ne sont pas
n'est plus pris en charge par les émetteurs-récepteurs Vishay.

## Comment ça marche

La transmission dans un mode compatible IrDA (parfois appelé SIR pour Serial IR) utilise, dans le cas le plus simple, un port USB vers UART
interface, ou un microcontrôleur avec un port série.
Un module codeur/décodeur supplémentaire connecté entre l'interface UART et l'émetteur-récepteur est utilisé pour réduire la longueur de bit à
un maximum de 3/16 de sa longueur d'origine, pour des besoins d'économie d'énergie. Le signal optique est transmis par l'émetteur infrarouge
diode d'un émetteur-récepteur à la partie réceptrice du deuxième émetteur-récepteur.
Ce type de transmission couvre la plage de données jusqu'à 115,2 kbit/s, ce qui correspond au débit de données maximum pris en charge par la norme.
UART (voir Fig. 1). La demande minimale de vitesse de transmission pour IrDA n’est que de 9 600 bit/s. Toutes les transmissions doivent être démarrées
à cette fréquence pour permettre la compatibilité. Des vitesses plus élevées sont une question de négociation des ports après l'établissement des liaisons.
Les interfaces typiques pour les différents modes sont illustrées à la Fig. 2. Dans le chapitre suivant « Standard IrDA - Couche physique », le
les définitions de la norme IrDA sont données.
La puissance de sortie optique et la sensibilité du récepteur sont réglées à un niveau où une activité de type « viser et tirer » (± 15°) est suffisante pour
communication point à point, mais empêche la pollution de l'environnement par une énergie parasite inutile. Transmission sur un
une distance d'au moins 1 m est assurée. L'extrémité avant du détecteur reçoit le signal transmis, remodèle le signal et le transmet à
Le port. Le système fonctionne en mode semi-duplex qui permet à un seul sens de transmission d'être actif à un moment donné.
Pour des fréquences allant jusqu'à 115,2 kbit/s, l'intensité de sortie minimale est définie à 40 mW/sr.
La longueur d'onde choisie pour le standard est comprise entre 850 nm et 900 nm
