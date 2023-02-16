# Les certificats

Le problème principal dans les communications sécurisés : c'est que l'on n'a aucune garantie sur l'identité du serveur avec lequel on communique. N'importe qui peut générer un couple clé public / clé privé et commencer à chiffrer les informations avec le client. Il faut donc un moyen de s'assurer que le serveur est bien celui qui correspond au nom de domaine. 

Pour cela on utilisera un système de certificats. Les certificats peuvent être assimilés à des cartes d'identité virtuelles. Comme dans la réalité ces cartes d'identité, une fois vérifiées, permettent de s'assurer que la personne que l'on a en face de nous est bien la bonne. Les certificats seront ainsi utilisés pour signer les clés publiques.

Les certificats portent l'extensions **.der** ou **.pem**. 
On trouve l'extension **.key** pour les clefs privées.

## Les certificats X509.v3

Généralement encodé en base64 (réversible et décodable) ils contiennent les éléments suivants :

![image](https://user-images.githubusercontent.com/62567511/218231337-6d365593-84a0-49df-a78d-a95471fb3d50.png)

Exemple d'un certificat X509 (1024 bytes RSA): 

```
-----BEGIN CERTIFICATE-----
MIICVjCCAb8CAg37MA0GCSqGSIb3DQEBBQUAMIGbMQswCQYDVQQGEwJKUDEOMAwG
A1UECBMFVG9reW8xEDAOBgNVBAcTB0NodW8ta3UxETAPBgNVBAoTCEZyYW5rNERE
MRgwFgYDVQQLEw9XZWJDZXJ0IFN1cHBvcnQxGDAWBgNVBAMTD0ZyYW5rNEREIFdl
YiBDQTEjMCEGCSqGSIb3DQEJARYUc3VwcG9ydEBmcmFuazRkZC5jb20wHhcNMTIw
ODIyMDUyNzIzWhcNMTcwODIxMDUyNzIzWjBKMQswCQYDVQQGEwJKUDEOMAwGA1UE
CAwFVG9reW8xETAPBgNVBAoMCEZyYW5rNEREMRgwFgYDVQQDDA93d3cuZXhhbXBs
ZS5jb20wgZ8wDQYJKoZIhvcNAQEBBQADgY0AMIGJAoGBAMYBBrx5PlP0WNI/ZdzD
+6Pktmurn+F2kQYbtc7XQh8/LTBvCo+P6iZoLEmUA9e7EXLRxgU1CVqeAi7QcAn9
MwBlc8ksFJHB0rtf9pmf8Oza9E0Bynlq/4/Kb1x+d+AyhL7oK9tQwB24uHOueHi1
C/iVv8CSWKiYe6hzN1txYe8rAgMBAAEwDQYJKoZIhvcNAQEFBQADgYEAASPdjigJ
kXCqKWpnZ/Oc75EUcMi6HztaW8abUMlYXPIgkV2F7YanHOB7K4f7OOLjiz8DTPFf
jC9UeuErhaA/zzWi8ewMTFZW/WshOrm3fNvcMrMLKtH534JKvcdMg6qIdjTFINIr
evnAhf0cwULaebn+lMs8Pdl7y37+sfluVok=
-----END CERTIFICATE-----
```

En décodant ce certificat on obtient : (A l'aide de : https://certificatedecoder.dev/)

```
Issued To: C=JP, ST=Tokyo, O=Frank4DD, CN=www.example.com
Issued By: C=JP, ST=Tokyo, L=Chuo-ku, O=Frank4DD, OU=WebCert Support, CN=Frank4DD Web CA, E=support@frank4dd.com
Serial Number: 0d fb
Issued On: Wed Aug 22 2012 07:27:23 GMT+0200 (heure d’été d’Europe centrale)
Expires On: Mon Aug 21 2017 07:27:23 GMT+0200 (heure d’été d’Europe centrale)
SHA-256 Fingerprint: e4 5e 46 4c f3 b1 04 60 0e b1 5c ae 63 3a 94 06 3a e2 d1 1d 98 0d 38 83 a3 08 90 6e ce a8 1a 05
SHA-1 Fingerprint: e1 b2 b8 e5 ec 19 d3 45 a4 f9 af ec 86 94 f0 d9 c0 aa 25 cf
```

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







