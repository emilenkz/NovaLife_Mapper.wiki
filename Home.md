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
Vous exportez une sauvegarde depuis un serveur sous la forme d'un fichier JSON afin de pouvoir l'importer dans les sauvegardes d'un autre serveur. 
![image](https://github.com/user-attachments/assets/b2264eb6-ac2b-4490-9a13-a072545b4d81)

### Pour partager votre décoration à d'autres serveurs, vous devez:
- Exporter votre sauvegarde
- Récupérer le fichier JSON généré à l'emplacement indiqué et le partager avec quiconque souhaite utiliser votre décoration !

### Pour installer la décoration d'un autre serveur, vous devez:
- Déposer le fichier JSON dans votre dossier `Plugins/ModKit/Mapper/Partage`.
- Lancer votre jeu et ouvrir le panel Mapper.
- Cliquer sur "Importer une sauvegarde".
- Sélectionner le fichier souhaité.
- Retourner à la racine du menu Mapper et cliquer sur "Vos sauvegardes". Vous devriez y retrouver la sauvegarde fraîchement importée !


## 🔥 Problèmes rencontrés
_Les soucis rapportés par la communauté seront inscrits ici, accompagnés de leurs solutions au fur et à mesure._

## Reporter un bug ou/et faire des suggestions
Merci de bien vouloir [créer une issue](https://github.com/Aarnow/NovaLife_Mapper/issues).  
Si vous n'avez pas de compte GitHub, vous pouvez passer par le post discord présentant ce plugin.
