Ce sont les instructions pour installer tout le software necessaire sur une raspberry pi. IMPORTANT : Ce programme marche sur une raspberry pi B3+ et superieurs.
# Cloner le Repositoire
Pour cloner le repositoire nous avons besoin d'installer git
```bash
sudo apt install -y git
```
Apres avoir cloner le repo on va le cloner
```bash
git clone https://github.com/MeletChirino/Linky4Teens.git
```
Finalement on rentre dans le dossier du repo
```bash
cd Linky4Teens/
```
# Installer le logiciel
Il y existe déjà un script qui fait tout le procesus d'installation de logiciel, configuration en tant que Access Point, creation de l'environement virtuelle et deploy de l'application django sur le serveur apache du raspberry.
```bash
bash install.sh
```
Si vous voulez voire le processus pas a pas vous pouvez lire les autres pages de la documentation.