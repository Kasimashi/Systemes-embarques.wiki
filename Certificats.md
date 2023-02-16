# Les certificats

Le problème principal dans les communications sécurisés : c'est que l'on n'a aucune garantie sur l'identité du serveur avec lequel on communique. N'importe qui peut générer un couple clé public / clé privé et commencer à chiffrer les informations avec le client. Il faut donc un moyen de s'assurer que le serveur est bien celui qui correspond au nom de domaine. (Ils portent l'extensions **.der** ou **.pem**. On trouve l'extension **.key** pour les clefs privées.)

Pour cela on utilisera un système de certificats. Les certificats peuvent être assimilés à des cartes d'identité virtuelles. Comme dans la réalité ces cartes d'identité, une fois vérifiées, permettent de s'assurer que la personne que l'on a en face de nous est bien la bonne. Les certificats seront ainsi utilisés pour signer les clés publiques.

## Les certificats X509.v3

Généralement encodé en base64 (réversible et décodable) ils contiennent les éléments suivants :

![image](https://user-images.githubusercontent.com/62567511/218231337-6d365593-84a0-49df-a78d-a95471fb3d50.png)

## Révocation du certificat

La révocation consiste à ne plus croire le certificat pour plusieurs raisons : 
- La date du certificat est expirée
- La clef privée a été compromise ou perdu
- Usage illicite
- Un utilisateur a quitté le poste
- (...)

Pour vérifier la révocation d'un certificat on utilise un CRL (Certificate Revocation List).
Cela se fait à partir soit à partir : 
- d'une URL public et connu par exemple : https://toto.com/CertificateRevoc.crl
- en téléchargeant la liste des certificats révoqués
- de l'URI : CRL Distribution Points (CDP)
- d'une URL contenue dans le certificat racine
- d'une URL contenue dans le certificat

![image](https://user-images.githubusercontent.com/62567511/219292180-e73d1da0-5861-4623-93d0-2719a8224eb9.png)

Pour ouvrir un fichier crl on peux le faire avec openssl via la commande `openssl crl -inform DER -text -noout -in mycrl.crl`







