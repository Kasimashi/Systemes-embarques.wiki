# Boot

Le répertoire /boot a été longuement cité dans la sous-section concernant le noyau Linux. Ce répertoire contient en effet les parties statiques du noyau Linux ainsi que les fichiers auxiliaires comme la carte mémoire interne du noyau ou System.map. 
Le répertoire contient également les fichiers utilisés par le chargeur LILO.

Dans une distribution Linux classique, le noyau est physiquement représenté par un
fichier localisé sur le répertoire /boot :

```
└──╼ $ls -l /boot/vmlinuz-6.0.0-2parrot1-amd64 
-rw-r--r-- 1 root root 7760000 oct.  18 15:17 /boot/vmlinuz-6.0.0-2parrot1-amd64
```

