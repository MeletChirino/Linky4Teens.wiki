L'interface graphique est développé à partir d'un framework web écrit en python appelé Django. Comme django est largement utilisé pour la programmation web pour l'utiliser nous aurions besoin d'un web browser comme google chrome, opera, microsoft edge, etc. La raison pour avoir choisi django est le fait que nous pouvons l'utiliser depuis toutes les appareils modernes avec une connection wifi direct entre la raspberry pi qui sera le server et notre appareil (android, iphone, windows, MacOS, ...) comme client. En plus, HTML est facile pour programmer comme interface Graphique et django utilise une base de donnés facile pour l'utilisateur meme s'il connais pas le language SQL.

# Modele de DJango
Le mode de fonctionement de django est le suivant : 
- Le client envoie une request au server avec un lien (dans ce cas le lien ingresé est `10.20.1.1/home/`).
- Dans le fichier `new_gui/new_gui/urls.py` on fera la liaison entre le lien et une fonction (ou une class) écrit en python. 
Habituellement, c'est applelé le view et se trouve dans le fichier `new_gui/new_gui/views.py`. Voici l'exemple du code url de ce projet : 
```python
from django.contrib import admin
from django.urls import path
#local views
from .views import serial_list, report_page

urlpatterns = [
    path('admin/', admin.site.urls),
    path('home/', serial_list, name='home'),
    path('graph/', report_page, name='report_page'),
]
```
Nous pouvons ajouté des nouvelles fonctions depuis le fichier views et les associer avec une nouvelle page. Ici nous n'avons disponibles que 3 pages : 
1. `10.20.1.1/home/`
2. `10.20.1.1/admin/`
3. `10.20.1.1/graph/`

- Le script python va faire le traitement des donnés (dans ce cas il va faire la connexion avec le temoin et la raspberry) et va envoyer les donnés vers une modèle HTML où il va "remplir des spaces". Nous pouvons envoyer tout type de donnés en tant qu'il soient dans une dictionnaire python. La ligne final de la fonction va indiquer le nom du modèle HTML et le dictionnaire envoyé (le context). Voici un exemple : 
```python
data = {#cest le dictionnaire envoye
    'img': img_path,
    'speed': speed.tolist(),
    'mean_speed': distance[-1]/times[-1],
    'state': relay_state,
}

#la ligne suivante indique le nom du modele HTML et le dictionnaire avec les donnés
return render(request, 'index.html', context=data)
```

- L'information reçue dans le fichier HTML sera montré avec des etiquetes du type `{{ img }}`. Il est possible aussi d'utiliser des fonctions if et for si nous envoyons des listes ou tuples.  Voici un exemple de l'utilisation du dictionnaire montré avant : 
```htmldjango
<img src="{% static 'img/graph.png' %}" >

{% for vel in speed %}
    <p> vel = {{ vel }}</p><br>
{% endfor %}

<p> Mean speed = {{mean_speed}} </p>

```
Les fichiers HTML se trouvent dans le dossier `new_gui/templates/`.

Une dernière remarque, django permet d'utiliser les fichiers html par bloques du code donc la base reste toujours le meme fichier `base.html` et les reste change le block `MainContent`. Comme ça nous pouvons utiliser des codes modulaires avec HTML.

- Finalement, toutes les fichiers comme le CS, SCSS et JS se trouvent dans le dossier `static/` et pour utiliser ces codes il faut ecrire l'etiquette suivant `{% load static %}` au debut de chaque page HTML et apres appeler le fichier specifique avec l'etiquette `{% static 'js/my_code.js' %}`