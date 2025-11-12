# Processus de fabrication des cartes électroniques (PCB assemblés)

## 1. Préparation du PCB
- Fabrication des pistes, vias et pastilles selon le schéma du circuit.
- Ajout éventuel de masque de soudure et de marquages (silk screen).

## 2. Application de la pâte à braser
- **Machine de jetting / dépôt de pâte à braser** :  
  - Dépose précise de pâte à braser (microbilles d’étain + flux) sur chaque pastille.  
  - Le jetting permet un dépôt précis pour pastilles fines ou BGA.

## 3. Placement des composants
- **Pick and Place** :  
  - Prend chaque composant (CMS) et le place exactement sur la pâte déposée.  
  - Rapidité et précision élevées, pour BGA, LGA, QFN, etc.

## 4. Soudure des composants CMS
- **Four à refusion (Reflow Oven)** :  
  - Chauffe le PCB pour faire fondre la pâte à braser.  
  - Les composants restent en place grâce à la tension superficielle.  
  - Refroidissement pour solidifier les soudures.

## 5. Contrôle qualité
- **Rayon X (X-ray inspection)** :  
  - Inspection des soudures invisibles (BGA, LGA).  
  - Détecte soudures manquantes, ponts, billes mal alignées ou défauts internes.

## 6. Soudure des composants traversants
- **Machine à vague selective (Selective Wave Soldering)** :  
  - Pour composants traversants ou CMS spécifiques.  
  - La vague de soudure fondue touche uniquement les pastilles ciblées.

## 7. Correction et réparation
- **Machine de rework (Rework Station)** :  
  - Retrait, remplacement ou ressoudage de composants défectueux.  
  - Utilisée après inspection X-ray ou AOI.

## 8. Nettoyage
- **Machine à lavage (PCB Cleaning Machine)** :  
  - Élimine les résidus de flux et contaminants.  
  - Améliore la fiabilité à long terme.

## 9. Tests finaux
- **Test électrique / AOI / In-Circuit Testing** :  
  - Vérifie la connectivité et le fonctionnement des composants.  
  - Défauts corrigés via rework si nécessaire.

---

### Résumé du flux principal

1. PCB préparé  
2. Pâte à braser (jetting)  
3. Pick & Place  
4. Refusion  
5. Inspection X-ray / AOI  
6. Soudure traversante (Selective Wave)  
7. Rework  
8. Lavage  
9. Test final
