# FAQ :

- **Comment savoir ou est placer le code dans les différentes mémoires ? (Flash Interne, SRAM Interne ...)?**

C'est le script du Linker qui est responsable du placement du code en mémoire.

- **Comment affecter les valeurs de l'addresse 0 (Stack Pointeur) et l'addresse 4 (Program Counter) ?**

Via le fichier assembleur startup_xxx.s