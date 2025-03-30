## 🚀 Installer Mapper sur votre serveur
Téléchargez le fichier compilé (format .dll) disponible dans les assets de [la dernière release](https://github.com/Aarnow/NovaLife_Mapper/releases/latest).  
Ce plugin est développé sous **ModKit**, vous devrez également [télécharger ses dépendances (ModKit & AAMenu)](https://github.com/Aarnow/NovaLife_ModKit-Releases/releases/latest).  
Glissez les fichiers `mapper.dll`, `modkit.dll` et `AAMenu.dll` dans le dossier **Plugins** de votre serveur.  
L'installation est terminée !

## 📌 Comment l'utiliser
Pour accéder au panel du plugin Mapper, vous devez être administrateur sur votre serveur.  
Ensuite vous pouvez y accéder :  
- Par le panel **AAMenu** (touche P par défaut) -> **Administration** -> **Plugins** -> **Mapper**
- En accès rapide avec la commande **/mapper**

## ▶️ Fonctionnalités
- Consulter le nombre d'objets d'un terrain
- Vider complètement un terrain
- Sauvegarder la décoration d'un terrain
- Téléportation sur le terrain d'une sauvegarde
- Charger une sauvegarde en écrasant la décoration existante du terrain
- Charger une sauvegarde en ajoutant la décoration à celle existante du terrain
- Supprimer une sauvegarde
- Exporter une sauvegarde
- Importer un sauvegarde

### Comprendre l'importation/exportation  
Vous exportez une sauvegarde depuis un serveur, sous la forme d'un fichier JSON afin de pouvoir l'importer dans les sauvegardes d'un autre serveur.  
![image](https://github.com/user-attachments/assets/b2264eb6-ac2b-4490-9a13-a072545b4d81)

### Pour partager votre décoration à d'autres serveurs, vous devez:
- exporter votre sauvegarde
- récupérer le fichier JSON généré au chemin qui vous est renseigné et partagé le à quiconque souhaite votre décoration !

### Pour installer la décoration d'un autre serveur, vous devez:
- Déposer le fichier JSON dans votre dossier `Plugins/ModKit/Mapper`
- Lancer votre jeu et ouvrir le panel Mapper
- Cliquer sur "Importer une sauvegarde"
- Sélectionner le fichier que vous souhaitez
- Retourner à la racine du menu Mapper et cliquez sur "Vos sauvegardes", vous devriez retrouver la sauvegarde fraichement importé !


## 🔥 Problèmes rencontrés
_Les soucis rapportés par la communauté seront inscrits ici, accompagnés de leurs solutions au fur et à mesure._
