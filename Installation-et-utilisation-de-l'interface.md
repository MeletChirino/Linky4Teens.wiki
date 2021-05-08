Avant de l'installation c'est important remarquer qu'il faut que le système soit connecte a l'internet et avoir la mot de passe pour le superuser. 

Les instructions montres ici seront sous un système de explotation linux avec le gestionnaire de logiciel `apt` parce qu'il est cense marcher sous un raspberry pi, si vous voulez installer cette interfaz graphique sous une distribution linux different renseignez vous sur le gestionnaire de logiciel utilise par tel distribution.

L'interface est developpe avec un framework web ecrit en python : Django. Si vous avez des questions par rapport au fonctionnement de l'interface vous pouvez lire la documentation de [Django](https://docs.djangoproject.com/en/3.2/).

Le modele utilise est [SB Admin2](https://startbootstrap.com/theme/sb-admin-2), un modele open-source de bootstrap qui peut etre modifie en tant que necessaire.

# Installation inital de software
Pour installer l'interface il nous faut installer quelques programs.  C'est aussi simple que copier et coller les commands suivantes. Il faut avoir la mot de passe pour les permis de superuser.
```bash
sudo apt install git python3-pip python3-venv libtiff5 libopenjp2-7 libatlas-base-dev
```

# Cloner le Repo
C'est important cloner le repo avec la commande suivante a fin de pouvoir mettre a jour avec possibles actualisations.
```bash
git clone https://github.com/MeletChirino/Linky4Teens.git
```

# Installer les modules
Pour installer les modules il nous faut creer un environement virtuelle et travailler dedans avec nos packages.

## Installer environement virtuelle
```bash
python3 -m venv ./venv
```
Une fois installer on procede a l'ouvrir
```bash
source venv/bin/activate
```
## Installer les modules
Pour installer les modules il nous faut entrer dans le dossier du projet. 
```bash
cd Linky4Teens/
```
Si vous n'etes pas sure du dossier vous pouvez taper `ls` sour la terminal et vous auriez une réponse comme ca :
```bash
README.md  new_gui  requirements.txt  temoin  uml  venv
```
Finalement vous tapez la commande suivante :
```bash
pip3 install -r requierements.txt
```
Et attendez jusq'a la fin de l'installation.
## Faire les migrations
Maintenant il faut faire les migrations. Si le repo esti mis a jour il faut refaire les migrations.
```bash
python3 manage.py makemigrations && python3 manage.py migrate
```
# Activer l'interface
Pour activer l'interface il faut vous placer dans le dossier `new_gui` et taper les command suivant :
```bash
python3 manage.py runserver 0.0.0.0:8000
```
Et voila l'interface marche bien sur `localhost` ou sous l'addresse ip en reseau local de votre appareil. N'oubliez pas mettre `localhost` comme un domaine authorise sur le fichier `new_gui/settings.py` en modifiant la ligne
```python
ALLOWED_HOSTS=[]
```
par
```python
ALLOWED_HOSTS=['localhost', '10.20.1.1']
```
# Utilisation
## Modifier le frontend
### HTML
Tous les fichiers HTML se trouvent sur le dossier `templates`. Dans ce framework nous avons la possibilite d'utiliser des "modeles" html pour ne pas recrire du code en html, donc le fichier `base.html` est la base.
### JS, CSS et SCSS
Les fichiers de Javascript ou css se trouvent sous `static/js` et `static/css` respectivement.


